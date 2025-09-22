# Bun SQLite Search Library

## Overview

A high-performance, type-safe TypeScript library for full-text search using SQLite FTS5 and Bun's native SQLite module. This library provides a modern, developer-friendly API for implementing powerful search functionality with minimal overhead.

## Why Bun SQLite Search?

### Performance Benefits
- **6-8x smaller storage** than MeiliSearch indexes
- **10x lower memory usage** (<75MB vs 800MB for MeiliSearch)
- **Native Bun integration** for maximum performance
- **No separate server** required - embedded solution
- **Minimal dependencies** - only Zod for validation and bun:sqlite

### Developer Experience
- **Type-safe API** with full TypeScript support
- **Clean, simple API** focused on essential search functionality
- **Zero configuration** for basic usage
- **Schema management** with clear create/get/update pattern
- **Result<T, Error> pattern** for explicit error handling

## Architecture

```
┌─────────────────────────────────────────┐
│           Application Layer             │
├─────────────────────────────────────────┤
│       Bun SQLite Search Library        │
│  ┌─────────────┬─────────────────────┐  │
│  │ Search      │ Index               │  │
│  │ Engine      │ Manager             │  │
│  └─────────────┴─────────────────────┘  │
│  ┌─────────────┬─────────────────────┐  │
│  │ Schema      │ Error               │  │
│  │ Tracking    │ Handling            │  │
│  └─────────────┴─────────────────────┘  │
├─────────────────────────────────────────┤
│            bun:sqlite                   │
├─────────────────────────────────────────┤
│          SQLite FTS5 Engine            │
└─────────────────────────────────────────┘
```

## Design Decisions

### API Philosophy
**Simple and straightforward** - No need to mimic MeiliSearch API. Clean API focused on essential search functionality.

### Schema Management
**Three-method pattern** for clear schema control:
- `search.createIndex(name, schema)` - Creates new index, throws if already exists
- `search.index(name, schema)` - Gets existing index, throws if schema mismatch
- `search.updateIndex(name, schema)` - Updates schema, recreates FTS table safely

### Multi-tenancy
**Out of scope** - Each application gets its own SQLite database file. For multi-tenant scenarios, use separate database files.

### Tokenization
**Default to unicode61** - Handles Unicode properly, works well for most languages. Other tokenizers (porter, trigram) can be added post-MVP.

### Error Handling
**Result<T, Error> pattern** - Explicit error handling without throwing exceptions for expected error cases.

### Performance (MVP)
**Prepared statement caching only** - Other optimizations (connection pooling, auto-optimization, streaming) are post-MVP.

### ORM Integration
**Not in MVP** - Future consideration for Drizzle or Kysely (both support bun:sqlite). No TypeORM.

### Package Name
**bun-sqlite-search** - Clear and discoverable.

### Internationalization
**Not in MVP** - Unicode61 tokenizer handles most languages adequately for initial version.

### Caching Strategy (Post-MVP Research)
Explore memory/file hybrid options:
1. **SQLite WAL mode with shared cache**
2. **In-memory SQLite + periodic sync**
3. **Custom caching layer**
4. **SQLite PRAGMA cache_size increase**

## API Design

### Core Types

```typescript
import { z } from 'zod';

// Zod schema for document validation and type inference
// Users define their document structure with Zod
const ArticleSchema = z.object({
  id: z.number(),
  title: z.string(),
  content: z.string(),
  author: z.string(),
  tags: z.array(z.string()),
  createdAt: z.date()
});

type Article = z.infer<typeof ArticleSchema>;

// Search configuration for FTS5
interface SearchConfig {
  searchable: string[];   // Fields to include in FTS5 index
  unindexed?: string[];   // Fields to store but not index
  weights?: Record<string, number>; // Post-MVP: Field boosting weights
}

// Internal FTS5 storage schema (auto-generated)
type FTS5Schema = Record<string, {
  type: 'text' | 'unindexed';
  weight?: number;
}>;

// Result pattern for error handling
type Result<T, E = Error> =
  | { success: true; data: T }
  | { success: false; error: E };

// Search result types
interface SearchResult<T> {
  hits: Array<Hit<T>>;
  totalHits: number;
  processingTimeMs: number;
  query: string;
  limit: number;
  offset: number;
}

interface Hit<T> {
  document: T;        // Mapped back to original types (arrays, dates)
  score: number;
  highlights?: Record<string, string>; // Post-MVP
  snippets?: Record<string, string>;   // Post-MVP
  matchInfo?: MatchInfo;               // Post-MVP
}

// Internal raw result from FTS5 (before type mapping)
interface RawHit {
  [key: string]: string | number;  // All fields as stored in FTS5
  score: number;
}

interface MatchInfo {
  matchedFields: string[];
  matchCount: number;
  termFrequency: Record<string, number>;
}

interface SearchOptions {
  limit?: number;
  offset?: number;
}
```

### Core Classes

#### `SearchEngine`
Main entry point for creating and managing search indexes.

```typescript
import { SearchEngine } from 'bun-sqlite-search';
import { z } from 'zod';
import pino from 'pino';

const logger = pino({ level: 'info' });
const search = new SearchEngine('search.db', logger);

// Change log level at runtime
search.setLogLevel('debug');

// Define your document schema with Zod
const ArticleSchema = z.object({
  id: z.number(),
  title: z.string(),
  content: z.string(),
  author: z.string(),
  tags: z.array(z.string()),
  createdAt: z.date()
});

// Create an index with Zod schema and search configuration
const articles = search.createIndex('articles', {
  schema: ArticleSchema,
  searchable: ['title', 'content', 'author', 'tags'],  // FTS5 indexed fields
  unindexed: ['id', 'createdAt']                       // Stored but not searchable
});
```

#### `SearchIndex<T>`
Type-safe interface for individual search indexes.

```typescript
// Example Zod schema definition
const ArticleSchema = z.object({
  id: z.number(),
  title: z.string(),
  content: z.string(),
  author: z.string(),
  tags: z.array(z.string()),    // Will be stored as "javascript bun tutorial"
  createdAt: z.date()           // Will be stored as Unix timestamp
});

type Article = z.infer<typeof ArticleSchema>;

// What FTS5 actually stores/returns (before type mapping)
interface ArticleRaw {
  id: number;
  title: string;
  content: string;
  author: string;
  tags: string;      // Space-separated: "javascript bun tutorial"
  createdAt: number; // Unix timestamp: 1705316200
  score: number;     // FTS5 rank score
}

// Get existing index (must provide matching schema)
// const articles = search.index('articles', { schema: ArticleSchema, searchable: [...] });

// Update existing index schema
// const articles = search.updateIndex('articles', { schema: NewArticleSchema, searchable: [...] });

// Add documents with automatic Zod validation and type conversion
const addResult = await articles.addDocuments([
  {
    id: 1,
    title: "Getting Started with Bun",
    content: "Bun is a fast JavaScript runtime...",
    author: "Jane Doe",
    tags: ["javascript", "bun", "tutorial"],  // → "javascript bun tutorial"
    createdAt: new Date()                      // → Unix timestamp
    // Invalid data would be caught by Zod validation
  }
]);

if (!addResult.success) {
  console.error('Validation failed:', addResult.error.message);
  // Zod provides detailed validation errors
}

// Search finds: "javascript", "bun", "tutorial" in tags field
// Date ranges (Post-MVP): WHERE createdAt BETWEEN 1705316200 AND 1705402600

// Search with full type safety (MVP version - no highlighting)
const results = await articles.search('bun javascript', {
  limit: 10,
  offset: 0
});

// Handle Result pattern
if (results.success) {
  const { hits, totalHits } = results.data;
  // hits[0].document has proper types: tags is string[], createdAt is Date
  console.log(hits[0].document.tags); // ["javascript", "bun", "tutorial"]
  console.log(hits[0].document.createdAt); // Date object
} else {
  console.error('Search failed:', results.error.message);
}
```

### Search Methods (MVP)

#### Basic Search
```typescript
// Simple text search with Result pattern
const results = await articles.search('javascript tutorial');
if (results.success) {
  console.log(`Found ${results.data.totalHits} results`);
  results.data.hits.forEach(hit => {
    // Properly typed document with arrays and dates converted back
    console.log(hit.document.title);
    console.log(hit.document.tags); // string[] array
    console.log(hit.document.createdAt); // Date object
  });
}

// With options
const results = await articles.search('javascript tutorial', {
  limit: 10,
  offset: 0
});
```

### Index Management (MVP)

```typescript
// MVP: Basic CRUD operations with Result pattern
const addResult = await articles.addDocuments(documents);
if (!addResult.success) {
  console.error('Failed to add documents:', addResult.error);
}

const updateResult = await articles.updateDocuments(documents);
if (!updateResult.success) {
  console.error('Failed to update documents:', updateResult.error);
}

const deleteResult = await articles.deleteDocuments([1, 2, 3]);
if (!deleteResult.success) {
  console.error('Failed to delete documents:', deleteResult.error);
}

// Index operations
await articles.optimize(); // Optimize FTS index
await articles.rebuild();  // Rebuild from scratch
await articles.vacuum();   // Clean up unused space
```

### Enhanced Search Options (MVP)

```typescript
interface SearchOptions {
  limit?: number;                              // ✅ Native FTS5 support
  page?: number;                               // ✅ Developer-friendly (converted to offset)
  offset?: number;                             // ✅ Native FTS5 support (direct control)
  sortBy?: 'relevance' | 'date' | 'title';     // ✅ Native FTS5 support
  sortOrder?: 'asc' | 'desc';                  // ✅ Native FTS5 support
  minScore?: number;                           // ❌ Post-query filtering
  fields?: string[];                           // ✅ Native FTS5 support
}

// Example usage with page-based pagination
const results = await searchEngine.search('posts', 'typescript programming', {
  limit: 10,
  page: 3,           // Converted to offset = (3-1) * 10 = 20
  sortBy: 'relevance',
  sortOrder: 'desc',
  fields: ['title', 'content']
});

// Example usage with direct offset
const results = await searchEngine.search('posts', 'typescript programming', {
  limit: 10,
  offset: 20,        // Direct offset control
  sortBy: 'relevance',
  sortOrder: 'desc'
});
```

**Pagination Logic**:
```typescript
// Internal conversion when page is provided
function calculateOffset(options: SearchOptions): number {
  if (options.offset !== undefined) {
    return options.offset;
  }
  if (options.page !== undefined && options.limit !== undefined) {
    return (options.page - 1) * options.limit;
  }
  return 0;
}
```

**SQLite FTS5 Capabilities**:
- ✅ **Scoring**: Built-in `bm25()` function
- ✅ **Sorting**: `ORDER BY bm25(table_name)` or custom fields
- ✅ **Field-specific search**: `MATCH 'title:typescript content:programming'`
- ❌ **Score thresholds**: Apply after query execution

### Posts Example (MVP)

```typescript
import { SearchEngine } from 'bun-sqlite-search';
import { z } from 'zod';
import pino from 'pino';

const logger = pino({ level: 'info' });
const search = new SearchEngine('posts.db', logger);

// Define post schema
const PostSchema = z.object({
  id: z.number(),
  title: z.string(),
  content: z.string(),
  tags: z.array(z.string()),
  publishedAt: z.date(),
  author: z.string()
});

// Create index
const indexResult = await search.createIndex('posts', PostSchema, {
  searchable: ['title', 'content', 'tags'],
  unindexed: ['id', 'publishedAt', 'author']
});

// Add documents
const posts = [
  {
    id: 1,
    title: "Getting Started with SQLite FTS5",
    content: "Full-text search is powerful and efficient for searching large amounts of text content. SQLite FTS5 provides advanced search capabilities.",
    tags: ["sqlite", "search", "database"],
    publishedAt: new Date('2024-01-15'),
    author: "Jane Doe"
  },
  {
    id: 2,
    title: "TypeScript Best Practices",
    content: "TypeScript helps catch errors early and provides better tooling for JavaScript development.",
    tags: ["typescript", "programming", "javascript"],
    publishedAt: new Date('2024-01-20'),
    author: "John Smith"
  }
];

await search.addDocuments('posts', posts);

// Search with enhanced options
const results = await search.search('posts', 'typescript programming', {
  limit: 10,
  offset: 0,
  sortBy: 'relevance',
  sortOrder: 'desc'
});

console.log(results.data.hits);
// Returns array of matching posts with relevance scores
```

### Post-MVP Features

#### QueryBuilder
```typescript
// Post-MVP feature
const query = articles
  .query()
  .match('javascript AND (tutorial OR guide)')
  .where('author', 'Jane Doe')
  .orderBy('createdAt', 'desc')
  .limit(20);

const results = await query.execute();
```

#### Advanced Queries
```typescript
// Phrase search (Post-MVP)
const exact = await articles.phraseSearch('machine learning');

// Prefix search (Post-MVP)
const suggestions = await articles.prefixSearch('java');

// Boolean search (Post-MVP)
const complex = await articles.booleanSearch({
  must: ['javascript'],
  should: ['tutorial', 'guide'],
  mustNot: ['deprecated']
});

// Field-specific search (Post-MVP)
const titleOnly = await articles.searchInFields(['title'], 'tutorial');
```

#### Fuzzy Search
```typescript
// Typo tolerance - requires custom algorithm implementation
// SQLite FTS5 doesn't have built-in fuzzy search
const fuzzy = await articles.fuzzySearch('javascrpt', {
  maxTypos: 2,        // Levenshtein distance tolerance
  minWordLength: 4,   // Don't fuzzy match short words
  algorithm: 'levenshtein' // or 'soundex', 'metaphone'
});
```

#### Transactions
```typescript
// Post-MVP: Bulk operations with transactions
await articles.transaction(async (tx) => {
  await tx.addDocuments(batch1);
  await tx.updateDocuments(batch2);
  await tx.deleteDocuments(toDelete);
});
```

## Schema Persistence & Migration

### Schema Storage Solution

**Problem**: Zod schemas can't be stored directly in SQLite for runtime validation.

**Solution**: Use `zod-to-json-schema` and `json-schema-to-zod` packages to convert between Zod and JSON Schema.

```typescript
import { zodToJsonSchema } from 'zod-to-json-schema';
import { jsonSchemaToZod } from 'json-schema-to-zod';
import z from 'zod';

// Convert Zod schema to JSON Schema for storage
const jsonSchema = zodToJsonSchema(ArticleSchema);

// Store in database
await db.run(`
  INSERT INTO search_schemas (index_name, schema_version, schema_json)
  VALUES (?, 1, ?)
`, ['articles', JSON.stringify(jsonSchema)]);

// Retrieve and convert back to Zod
const stored = await db.get('SELECT schema_json FROM search_schemas WHERE index_name = ?', ['articles']);
const retrievedSchema = jsonSchemaToZod(JSON.parse(stored.schema_json));

// Use for runtime validation
const result = retrievedSchema.safeParse(data);
```

### Schema Validation Strategy

**Decision**: Use strict JSON Schema comparison for detecting schema mismatches.

```typescript
function schemasMatch(stored: any, newSchema: any): boolean {
  const storedStr = JSON.stringify(stored);
  const newStr = JSON.stringify(newSchema);
  return storedStr === newStr;
}

// In SearchIndex.index()
if (!schemasMatch(storedSchema, this.fts5Schema)) {
  throw new Error(`Schema mismatch for index '${this.name}'. Use updateIndex() to migrate.`);
}
```

### Prepared Statement Cache

**Decision**: LRU cache with configurable size (default: 50 statements).

```typescript
class StatementCache {
  private cache = new Map<string, sqlite.Statement>();
  private maxSize: number;

  constructor(maxSize = 50) {
    this.maxSize = maxSize;
  }

  get(key: string): sqlite.Statement | undefined {
    const stmt = this.cache.get(key);
    if (stmt) {
      this.cache.delete(key);
      this.cache.set(key, stmt);
    }
    return stmt;
  }

  set(key: string, stmt: sqlite.Statement): void {
    if (this.cache.size >= this.maxSize) {
      const firstKey = this.cache.keys().next().value;
      this.cache.delete(firstKey);
    }
    this.cache.set(key, stmt);
  }
}
```

### Performance & Scale Considerations

**Target Architecture**: CLI for writes + Web server for reads.

**Scale Characteristics**:
- **10k docs**: ~5-50MB storage, fast indexing, sub-millisecond searches
- **500k docs**: ~250MB-2.5GB storage, linear indexing time, O(log n) search performance

**FTS5 Benefits**:
- **Disk-based storage**: No memory limitations
- **No theoretical document limit**: Limited only by disk space
- **Efficient scaling**: Search performance scales logarithmically

**Large-Scale Considerations** (Post-MVP):
```typescript
// Batch operations for large datasets
async addDocumentsBatch(documents: any[], batchSize = 1000) {
  for (let i = 0; i < documents.length; i += batchSize) {
    const batch = documents.slice(i, i + batchSize);
    await this.addDocuments(batch);
  }
}

// Progress reporting for long operations
async rebuildIndex(onProgress?: (percent: number) => void) {
  // ... implementation with progress callbacks
}

// Search timeout for large datasets
async search(indexName: string, query: string, timeoutMs = 5000) {
  // ... implementation with timeout
}
```

### Post-MVP Performance Optimizations

#### 1. Batch Processing
For efficient ingestion of large document collections:

```typescript
async addDocumentsBatch(
  indexName: string,
  documents: any[],
  batchSize = 1000,
  onProgress?: (processed: number, total: number) => void
): Promise<Result<void, Error>> {
  const total = documents.length;

  for (let i = 0; i < documents.length; i += batchSize) {
    const batch = documents.slice(i, i + batchSize);
    const result = await this.addDocuments(indexName, batch);

    if (!result.success) {
      return result;
    }

    if (onProgress) {
      onProgress(Math.min(i + batchSize, total), total);
    }
  }

  return Result.success(void 0);
}
```

#### 2. Progress Reporting
Long-running operations with progress callbacks:

```typescript
interface ProgressOptions {
  onProgress?: (progress: ProgressInfo) => void;
  timeoutMs?: number;
}

interface ProgressInfo {
  stage: 'indexing' | 'optimizing' | 'migrating' | 'searching';
  processed: number;
  total: number;
  percentComplete: number;
  estimatedTimeRemaining?: number;
}

async rebuildIndex(
  indexName: string,
  options?: ProgressOptions
): Promise<Result<void, Error>> {
  // Implementation with progress reporting
}
```

#### 3. Query Caching
Cache frequent search results:

```typescript
class QueryCache {
  private cache = new Map<string, { result: SearchResult; timestamp: number }>();
  private ttl: number; // Time-to-live in milliseconds

  constructor(ttl = 60000) { // 1 minute default
    this.ttl = ttl;
  }

  get(key: string): SearchResult | null {
    const cached = this.cache.get(key);
    if (!cached) return null;

    if (Date.now() - cached.timestamp > this.ttl) {
      this.cache.delete(key);
      return null;
    }

    return cached.result;
  }

  set(key: string, result: SearchResult): void {
    this.cache.set(key, { result, timestamp: Date.now() });
  }
}
```

#### 4. Memory Optimization
For embedded and resource-constrained environments:

```typescript
interface MemoryOptions {
  maxCacheSize?: number;
  aggressiveCleanup?: boolean;
  memoryLimitBytes?: number;
}

class MemoryAwareSearchEngine extends SearchEngine {
  private memoryOptions: MemoryOptions;

  constructor(config: SearchEngineConfig, memoryOptions: MemoryOptions = {}) {
    super(config);
    this.memoryOptions = { maxCacheSize: 25, ...memoryOptions };
    // Implement memory monitoring and cleanup
  }

  private cleanupMemory(): void {
    // Clear old cache entries, optimize indexes, etc.
  }
}
```

#### 5. Index Compression
Reduce storage footprint for large indexes:

```typescript
async compressIndex(indexName: string): Promise<Result<void, Error>> {
  // Implement index compression techniques:
  // - Remove unused words
  // - Optimize token storage
  // - Vacuum database
  // - Analyze and rebuild statistics
}
```

#### 6. Advanced Search Features
Beyond basic FTS5 capabilities:

```typescript
interface AdvancedSearchOptions extends SearchOptions {
  fuzzy?: boolean;           // Fuzzy matching
  synonyms?: boolean;        // Synonym expansion
  phonetic?: boolean;        // Phonetic matching
  boostFields?: Record<string, number>; // Field relevance boosting
}

async advancedSearch(
  indexName: string,
  query: string,
  options: AdvancedSearchOptions
): Promise<SearchResult>;
```

### Migration Function

```typescript
async function migrateIndex(
  searchEngine: SearchEngine,
  indexName: string,
  newSchema: z.ZodSchema<any>
): Promise<Result<void, Error>> {
  try {
    // 1. Create temp index with new schema
    const tempIndexName = `${indexName}_temp_${Date.now()}`;
    const tempResult = await searchEngine.createIndex(tempIndexName, newSchema);

    if (!tempResult.success) {
      return Result.failure(tempResult.error);
    }

    // 2. Get all documents from old index
    const oldIndex = searchEngine.getIndex(indexName);
    const allDocs = await oldIndex.getAllDocuments();

    if (allDocs.success) {
      // 3. Transform and insert into temp index
      const tempIndex = searchEngine.getIndex(tempIndexName);
      for (const doc of allDocs.data) {
        await tempIndex.addDocument(doc);
      }
    }

    // 4. Drop old index and rename temp
    await searchEngine.dropIndex(indexName);
    await searchEngine.renameIndex(tempIndexName, indexName);

    return Result.success(void 0);
  } catch (error) {
    return Result.failure(error instanceof Error ? error : new Error(String(error)));
  }
}

// Usage example
const migrationResult = await migrateIndex(searchEngine, 'articles', NewArticleSchema);
if (!migrationResult.success) {
  console.error('Migration failed:', migrationResult.error);
}
```

## Example Implementation

### Core Engine Class

```typescript
import { Database } from 'bun:sqlite';

export class SearchEngine {
  private db: Database;
  private indexes: Map<string, SearchIndex<any>>;
  private schemas: Map<string, IndexSchema>;

  constructor(dbPath: string = ':memory:') {
    this.db = new Database(dbPath);
    this.indexes = new Map();
    this.schemas = new Map();
    this.initializeDatabase();
    this.loadPersistedSchemas();
  }

  private initializeDatabase() {
    // Enable WAL mode for better performance
    this.db.run('PRAGMA journal_mode = WAL');
    this.db.run('PRAGMA synchronous = NORMAL');
    this.db.run('PRAGMA cache_size = 10000');

    // Create metadata table for schema persistence
    this.db.run(`
      CREATE TABLE IF NOT EXISTS _search_metadata (
        index_name TEXT PRIMARY KEY,
        schema_json TEXT NOT NULL,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
      )
    `);
  }

  createIndex<T extends z.ZodRawShape>(name: string, config: {
    schema: z.ZodObject<T>;
    searchable: string[];
    unindexed?: string[];
    weights?: Record<string, number>;
  }): SearchIndex<z.infer<z.ZodObject<T>>> {
    // Validate schema has required id field
    const schemaShape = config.schema.shape;
    if (!schemaShape.id) {
      throw new Error(`Schema must include an 'id' field for document identification.`);
    }

    // Check if index already exists
    if (this.indexes.has(name)) {
      throw new Error(`Index '${name}' already exists. Use index() to get existing or updateIndex() to modify schema.`);
    }

    // Convert search config to FTS5 schema
    const fts5Schema = this.buildFTS5Schema(config);

    const index = new SearchIndex(this.db, name, config.schema, fts5Schema);
    this.indexes.set(name, index);

    // Persist config to metadata table
    this.persistIndexConfig(name, config);

    return index;
  }

  private buildFTS5Schema(config: {
    searchable: string[];
    unindexed?: string[];
    weights?: Record<string, number>;
  }): FTS5Schema {
    const fts5Schema: FTS5Schema = {};

    // Add searchable fields
    config.searchable.forEach(field => {
      fts5Schema[field] = {
        type: 'text',
        weight: config.weights?.[field]
      };
    });

    // Add unindexed fields
    config.unindexed?.forEach(field => {
      fts5Schema[field] = { type: 'unindexed' };
    });

    return fts5Schema;
  }

  index<T extends z.ZodRawShape>(name: string, config: {
    schema: z.ZodObject<T>;
    searchable: string[];
    unindexed?: string[];
  }): SearchIndex<z.infer<z.ZodObject<T>>> {
    const existingIndex = this.indexes.get(name);
    if (!existingIndex) {
      throw new Error(`Index '${name}' not found. Use createIndex() to create it first.`);
    }

    // TODO: Compare schemas and config for compatibility
    // For MVP, just return the existing index
    return existingIndex as SearchIndex<z.infer<z.ZodObject<T>>>;
  }

  updateIndex<T extends z.ZodRawShape>(name: string, config: {
    schema: z.ZodObject<T>;
    searchable: string[];
    unindexed?: string[];
    weights?: Record<string, number>;
  }): SearchIndex<z.infer<z.ZodObject<T>>> {
    // Validate schema has required id field
    const schemaShape = config.schema.shape;
    if (!schemaShape.id) {
      throw new Error(`Schema must include an 'id' field for document identification.`);
    }

    const existingIndex = this.indexes.get(name);
    if (existingIndex) {
      // Convert search config to FTS5 schema
      const fts5Schema = this.buildFTS5Schema(config);

      // Update existing index with new schema
      existingIndex.updateSchema(config.schema, fts5Schema);

      // Update persisted config
      this.persistIndexConfig(name, config);

      return existingIndex as SearchIndex<z.infer<z.ZodObject<T>>>;
    } else {
      // Create new index if it doesn't exist
      return this.createIndex(name, config);
    }
  }

  private schemasMatch(schema1: IndexSchema, schema2: IndexSchema): boolean {
    // Deep comparison of schema objects
    return JSON.stringify(schema1) === JSON.stringify(schema2);
  }

  private persistSchema(indexName: string, schema: IndexSchema): void {
    const stmt = this.db.prepare(`
      INSERT OR REPLACE INTO _search_metadata (index_name, schema_json, updated_at)
      VALUES (?, ?, CURRENT_TIMESTAMP)
    `);
    stmt.run(indexName, JSON.stringify(schema));
  }

  private loadPersistedSchemas(): void {
    try {
      const stmt = this.db.prepare(`
        SELECT index_name, schema_json FROM _search_metadata
      `);
      const rows = stmt.all() as Array<{ index_name: string; schema_json: string }>;

      for (const row of rows) {
        const schema = JSON.parse(row.schema_json) as IndexSchema;
        this.schemas.set(row.index_name, schema);

        // Recreate SearchIndex instances for existing indexes
        const index = new SearchIndex<any>(this.db, row.index_name, schema);
        this.indexes.set(row.index_name, index);
      }
    } catch (error) {
      // If metadata table doesn't exist or has issues, continue without persisted schemas
      console.warn('Could not load persisted schemas:', error);
    }
  }

  async close(): Promise<void> {
    this.db.close();
  }
}
```

### Index Class

```typescript
export class SearchIndex<T> {
  private db: Database;
  private name: string;
  private zodSchema: z.ZodType<T>;
  private fts5Schema: FTS5Schema;
  private tableName: string;
  private preparedStatements: Map<string, any>;

  constructor(db: Database, name: string, zodSchema: z.ZodType<T>, fts5Schema: FTS5Schema) {
    this.db = db;
    this.name = name;
    this.zodSchema = zodSchema;
    this.fts5Schema = fts5Schema;
    this.tableName = `${name}_fts`;
    this.preparedStatements = new Map();
    this.createTable();
  }

  private createTable() {
    const fields = Object.entries(this.fts5Schema)
      .map(([field, config]) => {
        if (config.type === 'unindexed') {
          return `${field} UNINDEXED`;
        }
        return field;
      })
      .join(', ');

    // Default to unicode61 tokenizer
    const tokenizer = 'unicode61';

    this.db.run(`
      CREATE VIRTUAL TABLE IF NOT EXISTS ${this.tableName}
      USING fts5(
        ${fields},
        tokenize='${tokenizer}'
      )
    `);
  }

  async search(query: string, options: SearchOptions = {}): Promise<Result<SearchResult<T>, Error>> {
    try {
      const startTime = performance.now();

      // Use prepared statement caching
      const cacheKey = 'search';
      let stmt = this.preparedStatements.get(cacheKey);
      if (!stmt) {
        stmt = this.db.prepare(`
          SELECT
            *,
            rank as score
          FROM ${this.tableName}
          WHERE ${this.tableName} MATCH ?
          ORDER BY rank
          LIMIT ? OFFSET ?
        `);
        this.preparedStatements.set(cacheKey, stmt);
      }

      const limit = options.limit || 20;
      const offset = options.offset || 0;

      const rawHits = stmt.all(query, limit, offset) as RawHit[];

      // Map raw FTS5 results back to original types
      const hits: Hit<T>[] = rawHits.map(rawHit => ({
        document: this.mapRawResultToDocument(rawHit) as T,
        score: rawHit.score
      }));

      const processingTimeMs = performance.now() - startTime;

      // Get accurate total count with separate query
      const countStmt = this.db.prepare(`
        SELECT COUNT(*) as total
        FROM ${this.tableName}
        WHERE ${this.tableName} MATCH ?
      `);
      const totalResult = countStmt.get(query) as { total: number };

      const result = {
        hits,
        totalHits: totalResult.total,
        processingTimeMs,
        query,
        limit,
        offset
      };

      return { success: true, data: result };
    } catch (error) {
      return { success: false, error: error as Error };
    }
  }

  private mapRawResultToDocument(rawResult: RawHit): T {
    const doc: any = {};
    const fields = Object.keys(this.fts5Schema);

    for (const field of fields) {
      if (field in rawResult && field !== 'score') {
        doc[field] = this.transformFieldFromStorage(field, rawResult[field], null);
      }
    }

    // Validate the reconstructed document with Zod
    const result = this.zodSchema.safeParse(doc);
    if (!result.success) {
      throw new Error(`Failed to reconstruct document: ${result.error.message}`);
    }

    return result.data;
  }

  async addDocuments(documents: T[]): Promise<Result<void, z.ZodError | Error>> {
    try {
      // Validate all documents with Zod first
      const validatedDocs = documents.map(doc => {
        const result = this.zodSchema.safeParse(doc);
        if (!result.success) {
          throw result.error;
        }
        return result.data;
      });

      const fields = Object.keys(this.fts5Schema);

      // Use prepared statement caching
      const cacheKey = 'insert';
      let stmt = this.preparedStatements.get(cacheKey);
      if (!stmt) {
        const placeholders = fields.map(() => '?').join(', ');
        stmt = this.db.prepare(`
          INSERT INTO ${this.tableName} (${fields.join(', ')})
          VALUES (${placeholders})
        `);
        this.preparedStatements.set(cacheKey, stmt);
      }

      // Insert validated and transformed documents
      for (const doc of validatedDocs) {
        const values = fields.map(field => this.transformFieldForStorage((doc as any)[field]));
        stmt.run(...values);
      }

      return { success: true, data: undefined };
    } catch (error) {
      if (error instanceof z.ZodError) {
        return { success: false, error };
      }
      return { success: false, error: error as Error };
    }
  }

  private transformFieldForStorage(value: any): any {
    // Handle arrays: convert to space-separated string
    if (Array.isArray(value)) {
      return value.join(' ');
    }
    // Handle dates: convert to Unix timestamp
    if (value instanceof Date) {
      return Math.floor(value.getTime() / 1000);
    }
    // Return other values as-is
    return value;
  }

  private transformFieldFromStorage(field: string, value: any, originalType: any): any {
    // This would be implemented based on type inference or schema metadata
    // For now, simplified version:

    // If original was array, split the string back to array
    if (field === 'tags' && typeof value === 'string') {
      return value.split(' ').filter(tag => tag.length > 0);
    }
    // If original was date, convert Unix timestamp back to Date
    if (field === 'createdAt' && typeof value === 'number') {
      return new Date(value * 1000);
    }
    return value;
  }

  async updateDocuments(documents: T[]): Promise<Result<void, Error>> {
    try {
      const fields = Object.keys(this.schema);
      const setClause = fields.filter(f => f !== 'id').map(f => `${f} = ?`).join(', ');

      // Use prepared statement caching
      const cacheKey = 'update';
      let stmt = this.preparedStatements.get(cacheKey);
      if (!stmt) {
        stmt = this.db.prepare(`
          UPDATE ${this.tableName}
          SET ${setClause}
          WHERE id = ?
        `);
        this.preparedStatements.set(cacheKey, stmt);
      }

      // FTS5 supports UPDATE operations directly
      for (const doc of documents) {
        const values = fields
          .filter(f => f !== 'id')
          .map(field => this.transformFieldForStorage((doc as any)[field]));
        values.push((doc as any).id); // Add id for WHERE clause
        stmt.run(...values);
      }

      return { success: true, data: undefined };
    } catch (error) {
      return { success: false, error: error as Error };
    }
  }

  async deleteDocuments(ids: (string | number)[]): Promise<Result<void, Error>> {
    try {
      // Use prepared statement caching
      const cacheKey = 'delete';
      let stmt = this.preparedStatements.get(cacheKey);
      if (!stmt) {
        stmt = this.db.prepare(`
          DELETE FROM ${this.tableName} WHERE id = ?
        `);
        this.preparedStatements.set(cacheKey, stmt);
      }

      // FTS5 supports DELETE operations directly
      for (const id of ids) {
        stmt.run(id);
      }

      return { success: true, data: undefined };
    } catch (error) {
      return { success: false, error: error as Error };
    }
  }

  async optimize(): Promise<void> {
    this.db.run(`INSERT INTO ${this.tableName}(${this.tableName}) VALUES('optimize')`);
  }

  async rebuild(): Promise<void> {
    this.db.run(`INSERT INTO ${this.tableName}(${this.tableName}) VALUES('rebuild')`);
  }

  async vacuum(): Promise<void> {
    this.db.run('VACUUM');
  }

  updateSchema(newZodSchema: z.ZodType<T>, newFTS5Schema: FTS5Schema): void {
    // Drop existing FTS table
    this.db.run(`DROP TABLE IF EXISTS ${this.tableName}`);

    // Clear prepared statement cache
    this.preparedStatements.clear();

    // Update schemas and recreate table
    this.zodSchema = newZodSchema;
    this.fts5Schema = newFTS5Schema;
    this.createTable();
  }
}
```

## Development Roadmap

### Phase 1: Core Library (MVP)
- [ ] Basic SearchEngine and SearchIndex classes
- [ ] Zod schema integration for runtime validation and type inference
- [ ] Search configuration (searchable/unindexed fields) with automatic FTS5 schema generation
- [ ] Schema persistence in _search_metadata table
- [ ] Simple text search with FTS5 (basic string queries)
- [ ] Accurate totalHits count with separate COUNT() query
- [ ] Document CRUD operations with Result<T, Error> pattern
- [ ] Automatic type conversion (arrays ↔ space-separated strings, dates ↔ Unix timestamps)
- [ ] Type mapping from FTS5 raw results back to original TypeScript interfaces
- [ ] TypeScript type definitions and interfaces
- [ ] Offset-based pagination (not page-based)
- [ ] Prepared statement caching (unlimited for MVP)
- [ ] Result<T, Error> pattern for search operations, throw for programming errors
- [ ] Unit tests
- [ ] Documentation

**MVP Features Only**: Basic search, CRUD operations, type safety, offset pagination, prepared statement caching, proper error handling.

**Explicitly NOT in MVP**: Highlighting, fuzzy search, transactions, query builder, boolean queries, phrase search, prefix search.

### Phase 2: Advanced Search Features
- [ ] Phrase and prefix search
- [ ] Boolean queries with AND/OR/NOT
- [ ] Result highlighting and snippets (wrap matched terms in HTML)
- [ ] Field boosting with weight support
- [ ] Custom scoring and ranking
- [ ] Field-specific search
- [ ] Query builder pattern
- [ ] Fuzzy search implementation (custom algorithms)

**Fuzzy Search Approach**: Since SQLite FTS5 lacks built-in fuzzy search, we'll implement:
- **Levenshtein distance** for typo tolerance
- **Soundex/Metaphone** for phonetic matching
- **N-gram analysis** for partial matches
- **Pre-computed common misspellings** in the index

### Phase 3: Performance & Optimization
- [ ] Index optimization utilities
- [ ] Bulk operation optimizations
- [ ] Transactions for bulk operations
- [ ] Memory usage monitoring
- [ ] Performance benchmarks
- [ ] Query result caching (LRU cache)
- [ ] Connection pooling for concurrent usage

### Phase 4: Developer Experience
- [ ] Complex data migration system (beyond schema changes)
- [ ] Configuration management
- [ ] CLI tools for index management
- [ ] Integration examples
- [ ] Performance profiling tools

### Phase 5: Advanced Features
- [ ] Multi-language support with custom tokenizers
- [ ] Real-time index updates
- [ ] Advanced caching strategies (memory/file hybrid)
- [ ] Custom scoring algorithms
- [ ] Search analytics and metrics

### Phase 6: Ecosystem Integration
- [ ] Hono middleware
- [ ] Express middleware
- [ ] React hooks for search UI
- [ ] Vue composables
- [ ] Svelte stores

## Implementation Decisions

### ✅ **Total Count Implementation**
**Decision**: Use separate COUNT() query before main search for accurate `totalHits`.

### ✅ **Update/Delete Document Operations**
**Decision**:
- FTS5 **does support UPDATE and DELETE** operations directly
- Require `id` field (type: 'unindexed') in all schemas for document identification
- Use native FTS5 UPDATE/DELETE operations

### ✅ **Array Field Handling**
**Decision**: Store arrays as space-separated strings in FTS5 for searchability.
- Input: `["javascript", "bun", "tutorial"]`
- Storage: `"javascript bun tutorial"`
- Search: Can find individual terms like "javascript" or "bun"
- Retrieval: Convert back to array `["javascript", "bun", "tutorial"]`

### ✅ **Date Field Handling**
**Decision**: Store dates as Unix timestamps for efficient range queries (Post-MVP).
- Input: `new Date("2024-01-15T10:30:00Z")`
- Storage: `1705316200` (Unix timestamp)
- Future: `WHERE createdAt BETWEEN 1705316200 AND 1705402600`
- Retrieval: Convert back to `Date` object

### ✅ **Search Result Type Mapping**
**Decision**: Map FTS5 raw results back to original TypeScript types.
- FTS5 returns: `{ tags: "javascript bun", createdAt: 1705316200 }`
- Library returns: `{ tags: ["javascript", "bun"], createdAt: Date }`
- Users get properly typed objects that match their interfaces

### ✅ **Error Handling Pattern**
**Decision**:
- **Programming errors (throw)**: `createIndex`, `index`, `updateIndex`, missing id field
- **Operation errors (Result pattern)**: `search`, `addDocuments`, `updateDocuments`, `deleteDocuments`
- **Validation errors (ZodError in Result)**: Document validation failures return detailed Zod error messages

### ✅ **Prepared Statement Cache Management**
**Decision**: For MVP, unlimited cache size since we only have a few statement types (search, insert, update, delete, count). Post-MVP can add cache limits and eviction strategies if needed.

**Note**: Prepared statements are compiled SQL queries cached for reuse instead of parsing the same query multiple times.

### ✅ **Schema Persistence**
**Decision**: Store schema information in separate `_search_metadata` table within the same SQLite database for persistence across restarts.

### ✅ **Weight Field Usage (Post-MVP)**
**Decision**: Field boosting weights moved to Post-MVP. Zod schema includes optional weights configuration. Will research FTS5 per-field weight support vs custom scoring implementation.

### ✅ **Schema Persistence Limitation**
**Important Note**: Zod schemas cannot be serialized to JSON for persistence. On application restart, indexes must be recreated with their full Zod schema + configuration. This ensures type safety but requires explicit index recreation in application startup code.

## Testing Strategy

**Test Runner**: Bun's built-in test runner with real SQLite (no mocks)

### Core Test Categories

#### Basic CRUD Operations ✅ MVP
- Create and drop indexes
- Add, update, delete documents
- Search with various options
- Index optimization and maintenance

#### Schema Validation ✅ MVP
- Zod schema validation
- Schema mismatch detection
- Schema migration scenarios
- Type transformation correctness

#### Error Handling ✅ MVP
- Invalid search queries
- Database connection failures
- Schema validation failures
- Index not found errors

#### Advanced Features (Post-MVP)
- Large dataset handling
- Concurrency testing
- Performance benchmarks
- Memory usage monitoring

### Test Structure
```
tests/
├── basic-crud.test.ts
├── schema-validation.test.ts
├── error-handling.test.ts
├── examples/
│   └── posts-example.test.ts
└── performance/
    └── large-dataset.test.ts
```

## Package Configuration

### package.json
```json
{
  "name": "bun-sqlite-search",
  "version": "1.0.0",
  "description": "High-performance TypeScript search library using SQLite FTS5 and Bun",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "module": "dist/index.mjs",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.mjs",
      "require": "./dist/index.js"
    }
  },
  "files": [
    "dist",
    "README.md",
    "LICENSE"
  ],
  "keywords": [
    "search",
    "full-text-search",
    "sqlite",
    "fts5",
    "bun",
    "typescript",
    "meilisearch-alternative"
  ],
  "dependencies": {
    "zod": "^3.0.0",
    "zod-to-json-schema": "^3.24.0",
    "json-schema-to-zod": "^2.6.0",
    "pino": "^8.0.0"
  },
  "peerDependencies": {
    "bun": ">=1.0.0"
  },
  "engines": {
    "bun": ">=1.0.0"
  }
}
```

### TypeScript Configuration
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "declaration": true,
    "outDir": "dist",
    "rootDir": "src"
  }
}
```

## Conclusion

This library aims to provide a powerful, type-safe, and performant search solution that leverages Bun's native SQLite support. By building on proven SQLite FTS5 technology, we can offer a lightweight alternative to heavier search engines while maintaining excellent developer experience and performance characteristics.

The modular design allows for incremental adoption and extensibility, while the TypeScript-first approach ensures type safety and excellent IDE support. The roadmap provides a clear path from MVP to a comprehensive search ecosystem.