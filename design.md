# Design Document: Auto-Context Capture

## Overview

The Auto-Context Capture system is a VSCode extension that automatically preserves the "why" behind code decisions by monitoring developer activities, generating AI-powered context summaries, and providing instant retrieval of historical context. The system operates passively in the background, capturing context from multiple sources (browser history, chat discussions, ticket systems, code changes) and using Google Gemini API to generate structured summaries that explain what changed, why it changed, and what alternatives were considered.

The primary goal is to reduce developer onboarding time from months to weeks by preserving institutional knowledge that would otherwise be lost when developers leave or when context fades over time.

## Architecture

The system follows a modular architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────┐
│              VSCode Extension (Main)                     │
│  - Extension activation and lifecycle management        │
│  - Command palette integration                          │
│  - UI components (hovers, panels, webviews)            │
└────────────────┬────────────────────────────────────────┘
                 │
        ┌────────┴────────┐
        │                 │
┌───────▼────────┐  ┌────▼──────────┐
│ Activity       │  │ Context       │
│ Monitor        │  │ UI Layer      │
│                │  │               │
│ - Browser      │  │ - Hovers      │
│ - Chat         │  │ - Panels      │
│ - Tickets      │  │ - Search      │
│ - Code/Git     │  │ - Dashboard   │
└───────┬────────┘  └────┬──────────┘
        │                │
        │  ┌─────────────▼──────────┐
        │  │  Context Generator     │
        │  │  - Activity analysis   │
        │  │  - Gemini API calls    │
        │  │  - Summary generation  │
        │  └─────────────┬──────────┘
        │                │
        └────────┬───────┘
                 │
        ┌────────▼────────────┐
        │  Context Storage    │
        │  - SQLite database  │
        │  - FTS5 indexing    │
        │  - Query engine     │
        └─────────────────────┘
```

### Key Architectural Decisions

1. **Local-First Storage**: All context is stored locally in SQLite to ensure privacy, fast access, and no dependency on external services for retrieval
2. **Passive Monitoring**: Activity tracking happens in the background without interrupting developer workflow
3. **AI-Powered Summarization**: Google Gemini API processes raw activities into structured, human-readable context
4. **Incremental Capture**: Context is captured at commit time when the developer has completed a logical unit of work
5. **Multi-Source Integration**: Combines data from browsers, chat platforms, ticket systems, and code changes for comprehensive context

## Components and Interfaces

### 1. Activity Monitor

The Activity Monitor is responsible for tracking developer activities across multiple sources.

#### Browser Monitor
```typescript
interface BrowserActivity {
  url: string;
  title: string;
  timestamp: Date;
  visitDuration: number; // milliseconds
  source: 'stackoverflow' | 'documentation' | 'google' | 'other';
}

class BrowserMonitor {
  // Integrates with Chrome/Edge History API
  async getRecentActivity(since: Date): Promise<BrowserActivity[]>;
  
  // Filters to development-related sites
  private isDevelopmentRelated(url: string): boolean;
  
  // Categorizes the type of resource
  private categorizeSource(url: string): BrowserActivity['source'];
}
```

**Implementation Notes**:
- Uses Chrome/Edge History API via browser extension companion
- Filters URLs to development-related domains (Stack Overflow, MDN, GitHub, etc.)
- Tracks visit duration to identify significant research sessions
- Requires user permission for history access

#### Chat Monitor
```typescript
interface ChatActivity {
  platform: 'slack' | 'teams';
  threadId: string;
  threadUrl: string;
  participants: string[];
  summary: string; // First message or thread title
  timestamp: Date;
  messageCount: number;
}

class ChatMonitor {
  // Integrates with Slack SDK
  async getRecentThreads(since: Date): Promise<ChatActivity[]>;
  
  // Allows manual linking of threads to code
  async linkThreadToCode(threadId: string, codeElement: string): Promise<void>;
  
  // Extracts thread summary
  private extractThreadSummary(messages: any[]): string;
}
```

**Implementation Notes**:
- Uses Slack SDK for workspace integration
- Supports Teams as alternative via Microsoft Graph API
- Captures thread metadata without storing full message content (privacy)
- Allows developers to manually link relevant threads

#### Ticket Monitor
```typescript
interface TicketActivity {
  platform: 'github' | 'jira';
  ticketId: string;
  ticketUrl: string;
  title: string;
  description: string;
  status: string;
  timestamp: Date;
}

class TicketMonitor {
  // Integrates with GitHub Issues API
  async getRecentTickets(since: Date): Promise<TicketActivity[]>;
  
  // Extracts ticket references from commit messages
  extractTicketReferences(commitMessage: string): string[];
  
  // Extracts ticket references from branch names
  extractTicketFromBranch(branchName: string): string | null;
}
```

**Implementation Notes**:
- Uses GitHub REST API and Jira REST API
- Automatically detects ticket references in commits (e.g., "fixes #123", "PROJ-456")
- Extracts ticket IDs from branch names (e.g., "feature/PROJ-123-add-auth")

#### Code Monitor
```typescript
interface CodeChange {
  filePath: string;
  functions: string[]; // Modified function names
  classes: string[]; // Modified class names
  changeType: 'added' | 'modified' | 'deleted';
  linesChanged: number;
}

interface GitActivity {
  commitMessage: string;
  branchName: string;
  author: string;
  timestamp: Date;
  changes: CodeChange[];
}

class CodeMonitor {
  // Uses Tree-sitter for AST parsing
  async parseCodeChanges(diff: string, language: string): Promise<CodeChange[]>;
  
  // Tracks git operations
  async getGitActivity(): Promise<GitActivity>;
  
  // Identifies code elements (functions, classes) from AST
  private extractCodeElements(ast: any): { functions: string[], classes: string[] };
}
```

**Implementation Notes**:
- Uses Tree-sitter for language-agnostic AST parsing
- Supports JavaScript, TypeScript, Python, Java, Go, Rust, and more
- Integrates with VSCode's Git extension API
- Tracks which specific functions/classes were modified

### 2. Context Generator

The Context Generator uses Google Gemini API to analyze activities and generate structured context.

```typescript
interface ContextInput {
  codeChanges: CodeChange[];
  gitActivity: GitActivity;
  browserActivity: BrowserActivity[];
  chatActivity: ChatActivity[];
  ticketActivity: TicketActivity[];
}

interface GeneratedContext {
  summary: string; // What changed
  reasoning: string; // Why it changed
  businessRules: string[]; // Extracted requirements
  alternatives: Alternative[]; // Considered options
  references: Reference[]; // Links to sources
  author: string;
  timestamp: Date;
}

interface Alternative {
  approach: string;
  rejectionReason: string;
}

interface Reference {
  type: 'browser' | 'chat' | 'ticket';
  url: string;
  title: string;
}

class ContextGenerator {
  private geminiClient: GeminiClient;
  
  async generateContext(input: ContextInput): Promise<GeneratedContext>;
  
  // Builds prompt for Gemini API
  private buildPrompt(input: ContextInput): string;
  
  // Parses Gemini response into structured format
  private parseGeminiResponse(response: string): GeneratedContext;
}
```

**Gemini API Integration**:
```typescript
class GeminiClient {
  private apiKey: string;
  private model: string = 'gemini-2.5-flash'; // Free tier model
  
  async generateContent(prompt: string): Promise<string> {
    const response = await fetch('https://generativelanguage.googleapis.com/v1/models/gemini-2.5-flash:generateContent', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'x-goog-api-key': this.apiKey
      },
      body: JSON.stringify({
        contents: [{
          parts: [{ text: prompt }]
        }]
      })
    });
    
    const data = await response.json();
    return data.candidates[0].content.parts[0].text;
  }
}
```

**Prompt Template**:
```
You are analyzing a developer's code changes and activities to generate context documentation.

CODE CHANGES:
- Modified functions: [list]
- Commit message: [message]
- Files changed: [files]

RESEARCH ACTIVITIES:
- Stack Overflow: [URLs and titles]
- Documentation: [URLs and titles]
- Google searches: [search terms]

DISCUSSIONS:
- Slack threads: [thread summaries]

TICKETS:
- Related tickets: [ticket IDs and titles]

Generate a structured context summary with:
1. SUMMARY: What changed (1-2 sentences)
2. REASONING: Why this approach was chosen
3. BUSINESS RULES: Any requirements or constraints mentioned
4. ALTERNATIVES: Other approaches considered and why they were rejected
5. REFERENCES: Key sources that informed the decision

Format as JSON.
```

### 3. Context Storage

The Context Storage layer manages persistence and retrieval using SQLite with FTS5.

```typescript
interface StoredContext {
  id: string;
  codeElement: string; // e.g., "src/auth.ts::validateToken"
  elementType: 'function' | 'class' | 'file';
  version: number; // Increments with each update
  context: GeneratedContext;
  createdAt: Date;
}

class ContextStorage {
  private db: Database; // SQLite connection
  
  // Store new context
  async saveContext(codeElement: string, context: GeneratedContext): Promise<void>;
  
  // Retrieve latest context for code element
  async getLatestContext(codeElement: string): Promise<StoredContext | null>;
  
  // Retrieve full history for code element
  async getContextHistory(codeElement: string): Promise<StoredContext[]>;
  
  // Full-text search across all context
  async searchContext(query: string): Promise<StoredContext[]>;
  
  // Get context health metrics
  async getHealthMetrics(): Promise<HealthMetrics>;
}
```

**Database Schema**:
```sql
-- Main context table
CREATE TABLE context (
  id TEXT PRIMARY KEY,
  code_element TEXT NOT NULL,
  element_type TEXT NOT NULL,
  version INTEGER NOT NULL,
  summary TEXT NOT NULL,
  reasoning TEXT NOT NULL,
  business_rules TEXT, -- JSON array
  alternatives TEXT, -- JSON array
  references TEXT, -- JSON array
  author TEXT NOT NULL,
  created_at INTEGER NOT NULL,
  UNIQUE(code_element, version)
);

-- FTS5 virtual table for full-text search
CREATE VIRTUAL TABLE context_fts USING fts5(
  code_element,
  summary,
  reasoning,
  business_rules,
  content=context,
  content_rowid=rowid
);

-- Trigger to keep FTS index in sync
CREATE TRIGGER context_ai AFTER INSERT ON context BEGIN
  INSERT INTO context_fts(rowid, code_element, summary, reasoning, business_rules)
  VALUES (new.rowid, new.code_element, new.summary, new.reasoning, new.business_rules);
END;

-- Index for quick lookups
CREATE INDEX idx_code_element ON context(code_element);
CREATE INDEX idx_created_at ON context(created_at DESC);
```

### 4. Context UI Layer

The UI layer provides multiple ways to interact with captured context.

#### Hover Provider
```typescript
class ContextHoverProvider implements vscode.HoverProvider {
  async provideHover(
    document: vscode.TextDocument,
    position: vscode.Position
  ): Promise<vscode.Hover | null> {
    const codeElement = this.getCodeElementAtPosition(document, position);
    const context = await this.storage.getLatestContext(codeElement);
    
    if (!context) return null;
    
    const markdown = new vscode.MarkdownString();
    markdown.appendMarkdown(`**Context**: ${context.context.summary}\n\n`);
    markdown.appendMarkdown(`**Why**: ${context.context.reasoning}\n\n`);
    markdown.appendMarkdown(`[View full history](command:context.viewHistory?${codeElement})`);
    
    return new vscode.Hover(markdown);
  }
}
```

#### Search Panel
```typescript
class ContextSearchPanel {
  // Webview panel for natural language queries
  async search(query: string): Promise<StoredContext[]> {
    return await this.storage.searchContext(query);
  }
  
  // Renders search results in webview
  private renderResults(results: StoredContext[]): string {
    // HTML template for search results
  }
}
```

#### Health Dashboard
```typescript
interface HealthMetrics {
  totalFunctions: number;
  functionsWithContext: number;
  coveragePercentage: number;
  wellDocumented: number; // Multiple context entries
  missingContext: number;
  highRisk: number; // Complex functions without context
}

class HealthDashboard {
  async getMetrics(): Promise<HealthMetrics>;
  
  // Identifies functions needing context
  async getSuggestions(): Promise<string[]>;
  
  // Renders dashboard webview
  private renderDashboard(metrics: HealthMetrics): string;
}
```

#### Onboarding Mode
```typescript
class OnboardingMode {
  // Identifies critical components based on context frequency
  async getCriticalComponents(): Promise<string[]>;
  
  // Generates guided tour
  async generateTour(): Promise<TourStop[]>;
  
  // Interactive Q&A
  async answerQuestion(question: string): Promise<string>;
}

interface TourStop {
  codeElement: string;
  context: StoredContext;
  importance: number;
}
```

## Data Models

### Activity Aggregation
```typescript
interface AggregatedActivity {
  timeWindow: {
    start: Date;
    end: Date;
  };
  browser: BrowserActivity[];
  chat: ChatActivity[];
  tickets: TicketActivity[];
  git: GitActivity;
  codeChanges: CodeChange[];
}
```

### Context Capture Workflow
```typescript
interface CaptureWorkflow {
  state: 'idle' | 'collecting' | 'generating' | 'reviewing' | 'saved';
  activities: AggregatedActivity;
  generatedContext: GeneratedContext | null;
  userEdits: Partial<GeneratedContext> | null;
}
```

### Configuration
```typescript
interface ExtensionConfig {
  gemini: {
    apiKey: string;
    model: string;
  };
  integrations: {
    browser: {
      enabled: boolean;
      filterDomains: string[];
    };
    slack: {
      enabled: boolean;
      workspaceToken: string;
    };
    github: {
      enabled: boolean;
      token: string;
    };
    jira: {
      enabled: boolean;
      domain: string;
      token: string;
    };
  };
  capture: {
    autoPromptOnCommit: boolean;
    activityWindowMinutes: number; // How far back to look for activities
  };
}
```

## Correctness Properties

