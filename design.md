# Design Document: DocBuddy (Know Your Documents)

## Overview

DocBuddy is a Retrieval-Augmented Generation (RAG) system that enables users to query large document collections through natural language. The system prioritizes security and privacy by processing all data locally, with optional online model support under strict user control.

The architecture follows a modular pipeline design:
1. **Document Ingestion**: Extract text from various formats
2. **Embedding Generation**: Convert text to vectors using local models
3. **Vector Storage**: Store and index embeddings for fast retrieval
4. **Query Processing**: Convert user queries to embeddings and retrieve relevant chunks
5. **Response Generation**: Use LLM (local or online) to synthesize answers
6. **Source Attribution**: Track and display document sources

Key design principles:
- **Security-first**: All processing happens locally by default
- **Modularity**: Pluggable components for models, storage, and document sources
- **Performance**: Efficient indexing and retrieval for 1000+ documents
- **Transparency**: Clear indication of data flow and security status

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "User Interface Layer"
        CLI[CLI Interface]
        WEB[Web Interface]
    end
    
    subgraph "Application Core"
        QP[Query Processor]
        RM[Response Manager]
        MM[Model Manager]
    end
    
    subgraph "Document Processing"
        DI[Document Ingestor]
        TP[Text Processor]
        CH[Chunker]
    end
    
    subgraph "Storage Layer"
        VS[Vector Store]
        MS[Metadata Store]
        CS[Cache Store]
    end
    
    subgraph "Model Layer"
        EM[Embedding Model]
        LLM_LOCAL[Local LLM]
        LLM_ONLINE[Online LLM]
    end
    
    subgraph "Source Connectors"
        FS[File System]
        SP[SharePoint]
        BX[Box]
        OD[OneDrive]
    end
    
    subgraph "Security & Audit"
        AC[Access Control]
        AL[Audit Logger]
        SD[Security Dashboard]
    end
    
    CLI --> QP
    WEB --> QP
    QP --> RM
    RM --> MM
    MM --> EM
    MM --> LLM_LOCAL
    MM --> LLM_ONLINE
    
    DI --> TP
    TP --> CH
    CH --> EM
    EM --> VS
    
    FS --> DI
    SP --> DI
    BX --> DI
    OD --> DI
    
    VS --> QP
    MS --> QP
    CS --> DI
    
    MM --> AC
    MM --> AL
    AL --> SD
```

### Component Responsibilities

**User Interface Layer**:
- CLI: Command-line interface for queries and configuration
- Web Interface: Browser-based chat interface (optional)

**Application Core**:
- Query Processor: Handles user queries, retrieves relevant chunks
- Response Manager: Orchestrates LLM calls and formats responses
- Model Manager: Manages model loading, switching, and lifecycle

**Document Processing**:
- Document Ingestor: Reads files from various sources
- Text Processor: Extracts text from different formats
- Chunker: Splits documents into optimal-sized chunks

**Storage Layer**:
- Vector Store: Stores and indexes embeddings (ChromaDB or FAISS)
- Metadata Store: Stores document metadata and chunk mappings
- Cache Store: Caches downloaded cloud files and embeddings

**Model Layer**:
- Embedding Model: Generates vector embeddings (sentence-transformers)
- Local LLM: Runs inference locally (Ollama, llama.cpp)
- Online LLM: Calls external APIs (OpenAI, Anthropic)

**Source Connectors**:
- File System: Reads local directories
- SharePoint/Box/OneDrive: Cloud storage APIs

**Security & Audit**:
- Access Control: Enforces document-level restrictions
- Audit Logger: Logs online model usage
- Security Dashboard: Displays security status

## Components and Interfaces

### 1. Document Ingestor

**Purpose**: Load documents from various sources and extract text content.

**Interface**:
```python
class DocumentSource:
    """Abstract base for document sources"""
    def list_documents() -> List[DocumentMetadata]
    def read_document(doc_id: str) -> bytes
    def get_metadata(doc_id: str) -> DocumentMetadata
    def supports_incremental_sync() -> bool
    def get_changes_since(timestamp: datetime) -> List[DocumentMetadata]

class FileSystemSource(DocumentSource):
    """Local file system source"""
    def __init__(directory: Path, recursive: bool = True)

class SharePointSource(DocumentSource):
    """SharePoint connector"""
    def __init__(site_url: str, credentials: Credentials)

class BoxSource(DocumentSource):
    """Box connector"""
    def __init__(client_id: str, client_secret: str)

class OneDriveSource(DocumentSource):
    """OneDrive connector"""
    def __init__(client_id: str, client_secret: str)

class DocumentIngestor:
    """Orchestrates document loading"""
    def add_source(source: DocumentSource, source_id: str)
    def remove_source(source_id: str)
    def ingest_all(progress_callback: Callable) -> IngestResult
    def ingest_incremental(source_id: str) -> IngestResult
```

**Key Design Decisions**:
- Abstract `DocumentSource` interface allows pluggable sources
- Incremental sync support for cloud sources
- Progress callbacks for long-running operations
- Source IDs for managing multiple sources

### 2. Text Processor

**Purpose**: Extract text from various document formats.

**Interface**:
```python
class TextExtractor:
    """Abstract base for format-specific extractors"""
    def can_handle(file_path: Path) -> bool
    def extract_text(content: bytes, metadata: DocumentMetadata) -> ExtractedText

class PDFExtractor(TextExtractor):
    """Extract text from PDF files"""
    # Uses PyPDF2 or pdfplumber

class DOCXExtractor(TextExtractor):
    """Extract text from Word documents"""
    # Uses python-docx

class TextFileExtractor(TextExtractor):
    """Extract text from plain text and markdown"""
    # Direct reading with encoding detection

class TextProcessor:
    """Orchestrates text extraction"""
    def __init__()
    def register_extractor(extractor: TextExtractor)
    def process_document(content: bytes, metadata: DocumentMetadata) -> ProcessedDocument
```

**Key Design Decisions**:
- Strategy pattern for format-specific extraction
- Automatic format detection based on file extension and content
- Preserves metadata throughout processing
- Error handling for corrupted files

### 3. Chunker

**Purpose**: Split documents into optimal-sized chunks for embedding.

**Interface**:
```python
class ChunkingStrategy:
    """Abstract base for chunking strategies"""
    def chunk_text(text: str, metadata: DocumentMetadata) -> List[Chunk]

class FixedSizeChunker(ChunkingStrategy):
    """Fixed-size chunks with overlap"""
    def __init__(chunk_size: int = 512, overlap: int = 50)

class SemanticChunker(ChunkingStrategy):
    """Chunk by semantic boundaries (paragraphs, sections)"""
    def __init__(max_chunk_size: int = 512)

class Chunker:
    """Manages document chunking"""
    def __init__(strategy: ChunkingStrategy)
    def chunk_document(doc: ProcessedDocument) -> List[Chunk]
```

**Key Design Decisions**:
- Configurable chunking strategies
- Default: 512 tokens with 50-token overlap
- Preserves document structure metadata
- Each chunk links back to source document

### 4. Embedding Model

**Purpose**: Generate vector embeddings for text chunks and queries.

**Interface**:
```python
class EmbeddingModel:
    """Abstract base for embedding models"""
    def load_model(model_path: str)
    def embed_text(text: str) -> np.ndarray
    def embed_batch(texts: List[str]) -> np.ndarray
    def get_dimension() -> int
    def unload_model()

class SentenceTransformerEmbedding(EmbeddingModel):
    """Uses sentence-transformers library"""
    def __init__(model_name: str = "all-MiniLM-L6-v2")
    # Dimension: 384, Fast, Good quality

class OpenAIEmbedding(EmbeddingModel):
    """Uses OpenAI embedding API"""
    def __init__(api_key: str, model: str = "text-embedding-3-small")
    # Dimension: 1536, Requires API key
```

**Key Design Decisions**:
- Default: sentence-transformers "all-MiniLM-L6-v2" (384-dim, fast)
- Batch processing for efficiency
- Model lifecycle management (load/unload)
- Consistent interface for local and online embeddings

### 5. Vector Store

**Purpose**: Store, index, and retrieve document embeddings.

**Interface**:
```python
class VectorStore:
    """Abstract base for vector storage"""
    def initialize(dimension: int, persist_path: Path)
    def add_embeddings(chunks: List[Chunk], embeddings: np.ndarray, source_id: str)
    def search(query_embedding: np.ndarray, top_k: int = 5, filter: Dict = None) -> List[SearchResult]
    def delete_by_source(source_id: str)
    def get_stats() -> VectorStoreStats
    def persist()
    def load()

class ChromaVectorStore(VectorStore):
    """ChromaDB implementation"""
    def __init__(persist_directory: Path)

class FAISSVectorStore(VectorStore):
    """FAISS implementation for performance"""
    def __init__(persist_directory: Path, index_type: str = "IVF")
```

**Key Design Decisions**:
- Default: ChromaDB for ease of use
- FAISS option for large-scale performance
- Filtering by source for multi-source queries
- Persistent storage to disk
- Separate collections per source for isolation

### 6. Query Processor

**Purpose**: Process user queries and retrieve relevant document chunks.

**Interface**:
```python
class QueryFilter:
    """Filter criteria for queries"""
    source_ids: Optional[List[str]]
    document_ids: Optional[List[str]]
    date_range: Optional[Tuple[datetime, datetime]]

class SearchResult:
    """Single search result"""
    chunk: Chunk
    score: float
    document_metadata: DocumentMetadata
    source_id: str

class QueryProcessor:
    """Handles query processing"""
    def __init__(embedding_model: EmbeddingModel, vector_store: VectorStore)
    def process_query(query: str, top_k: int = 5, filter: QueryFilter = None) -> List[SearchResult]
    def rerank_results(results: List[SearchResult], query: str) -> List[SearchResult]
```

**Key Design Decisions**:
- Embedding-based similarity search
- Optional reranking for better relevance
- Filtering by source, document, date
- Returns scored results with full metadata

### 7. Model Manager

**Purpose**: Manage LLM lifecycle, switching, and access control.

**Interface**:
```python
class LLMModel:
    """Abstract base for LLM models"""
    def load_model(config: ModelConfig)
    def generate(prompt: str, context: List[str], max_tokens: int = 512) -> str
    def is_online() -> bool
    def get_info() -> ModelInfo
    def unload_model()

class OllamaModel(LLMModel):
    """Local LLM via Ollama"""
    def __init__(model_name: str = "llama2")

class LlamaCppModel(LLMModel):
    """Local LLM via llama.cpp"""
    def __init__(model_path: Path)

class OpenAIModel(LLMModel):
    """OpenAI API"""
    def __init__(api_key: str, model: str = "gpt-4")

class AnthropicModel(LLMModel):
    """Anthropic API"""
    def __init__(api_key: str, model: str = "claude-3-sonnet")

class ModelManager:
    """Manages model lifecycle and switching"""
    def __init__(access_control: AccessControl, audit_logger: AuditLogger)
    def register_model(model_id: str, model: LLMModel)
    def set_active_model(model_id: str) -> bool
    def get_active_model() -> LLMModel
    def list_models() -> List[ModelInfo]
    def check_access(model_id: str, documents: List[DocumentMetadata]) -> AccessDecision
```

**Key Design Decisions**:
- Support for multiple local LLM frameworks (Ollama, llama.cpp)
- Runtime model switching without restart
- Memory management (unload old, load new)
- Access control integration for online models
- Model information display (size, speed, capabilities)

### 8. Response Manager

**Purpose**: Orchestrate response generation with context and citations.

**Interface**:
```python
class ConversationContext:
    """Maintains conversation history"""
    messages: List[Message]
    max_history: int = 10
    
    def add_message(role: str, content: str)
    def get_context_window() -> List[Message]
    def clear()

class ResponseManager:
    """Generates responses with citations"""
    def __init__(model_manager: ModelManager, query_processor: QueryProcessor)
    def generate_response(
        query: str,
        context: ConversationContext,
        filter: QueryFilter = None,
        top_k: int = 5
    ) -> Response
    
class Response:
    """Response with citations"""
    text: str
    sources: List[SearchResult]
    model_used: str
    is_online: bool
```

**Key Design Decisions**:
- RAG pattern: retrieve then generate
- Conversation context management
- Automatic citation generation
- Clear indication of model type (local/online)
- Prompt engineering for accurate citations

### 9. Access Control

**Purpose**: Enforce document-level security restrictions.

**Interface**:
```python
class SecurityPolicy:
    """Security policy for documents"""
    document_id: str
    allow_online: bool
    allowed_models: Optional[List[str]]
    reason: str

class AccessControl:
    """Enforces security policies"""
    def __init__(policy_store: Path)
    def set_policy(document_id: str, policy: SecurityPolicy)
    def get_policy(document_id: str) -> SecurityPolicy
    def check_access(model_id: str, documents: List[DocumentMetadata]) -> AccessDecision
    def set_source_policy(source_id: str, allow_online: bool)
```

**Key Design Decisions**:
- Per-document and per-source policies
- Default: local-only for all documents
- Explicit opt-in for online models
- Policy persistence across sessions

### 10. Audit Logger

**Purpose**: Log all online model usage for transparency.

**Interface**:
```python
class AuditEntry:
    """Single audit log entry"""
    timestamp: datetime
    model_id: str
    query: str
    documents_accessed: List[str]
    source_ids: List[str]
    user_approved: bool

class AuditLogger:
    """Logs security-relevant events"""
    def __init__(log_path: Path)
    def log_online_query(entry: AuditEntry)
    def get_logs(start_date: datetime = None, end_date: datetime = None) -> List[AuditEntry]
    def export_logs(output_path: Path)
    def purge_logs()
```

**Key Design Decisions**:
- Immutable audit trail
- Queryable by date range
- Export capability for compliance
- User-controlled purging

## Data Models

### Core Data Structures

```python
@dataclass
class DocumentMetadata:
    """Metadata for a document"""
    document_id: str
    source_id: str
    filename: str
    file_path: str
    file_size: int
    created_at: datetime
    modified_at: datetime
    file_type: str
    hash: str  # For change detection

@dataclass
class ExtractedText:
    """Text extracted from a document"""
    document_id: str
    text: str
    metadata: DocumentMetadata
    extraction_method: str
    extraction_timestamp: datetime

@dataclass
class Chunk:
    """A chunk of text with metadata"""
    chunk_id: str
    document_id: str
    text: str
    start_pos: int
    end_pos: int
    chunk_index: int
    metadata: Dict[str, Any]

@dataclass
class ModelConfig:
    """Configuration for a model"""
    model_id: str
    model_type: str  # "local" or "online"
    model_path: Optional[str]
    api_key: Optional[str]
    parameters: Dict[str, Any]

@dataclass
class ModelInfo:
    """Information about a model"""
    model_id: str
    name: str
    type: str
    size_mb: Optional[int]
    is_loaded: bool
    is_online: bool
    performance_tier: str  # "fast", "balanced", "quality"

@dataclass
class IngestResult:
    """Result of document ingestion"""
    documents_processed: int
    documents_failed: int
    chunks_created: int
    embeddings_generated: int
    errors: List[str]
    duration_seconds: float
```

### Configuration Schema

```yaml
# config.yaml
sources:
  - id: "local-docs"
    type: "filesystem"
    path: "/path/to/documents"
    recursive: true
    
  - id: "sharepoint-hr"
    type: "sharepoint"
    site_url: "https://company.sharepoint.com/sites/hr"
    credentials:
      client_id: "${SHAREPOINT_CLIENT_ID}"
      client_secret: "${SHAREPOINT_CLIENT_SECRET}"
    allow_online: false  # Security policy

models:
  embedding:
    default: "sentence-transformers"
    models:
      - id: "sentence-transformers"
        type: "local"
        name: "all-MiniLM-L6-v2"
        
  llm:
    default: "ollama-llama2"
    models:
      - id: "ollama-llama2"
        type: "local"
        framework: "ollama"
        name: "llama2"
        performance_tier: "balanced"
        
      - id: "ollama-mistral"
        type: "local"
        framework: "ollama"
        name: "mistral"
        performance_tier: "fast"
        
      - id: "gpt-4"
        type: "online"
        provider: "openai"
        model: "gpt-4"
        api_key: "${OPENAI_API_KEY}"
        performance_tier: "quality"

vector_store:
  type: "chroma"  # or "faiss"
  persist_directory: "./data/vector_store"
  
chunking:
  strategy: "fixed_size"
  chunk_size: 512
  overlap: 50

retrieval:
  top_k: 5
  rerank: true

security:
  default_policy: "local_only"
  audit_log_path: "./data/audit.log"
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

After analyzing all acceptance criteria, I identified several redundancies:
- Properties 2.4 and 3.1 both test local storage of embeddings → Combined into Property 2
- Properties 4.5 and 6.1 both test citation presence → Combined into Property 8
- Properties 8.1 and 8.2 both test no network calls → Combined into Property 13
- Properties 3.5 and 9.3 both test corruption recovery → Combined into example test
- Properties 10.2 and 10.3 both test model configuration → Combined into Property 22

### Document Ingestion Properties

**Property 1: Complete format processing**
*For any* directory containing documents of supported formats (PDF, TXT, DOCX, MD), processing the directory should successfully extract text from all supported format files.
**Validates: Requirements 1.1, 1.2, 1.3**

**Property 2: Chunk size constraints**
*For any* document processed, all generated chunks should have size between 1 and max_chunk_size tokens (default 512), with the last chunk being the only exception if the document doesn't divide evenly.
**Validates: Requirements 1.5**

**Property 3: Metadata completeness**
*For any* document processed, the stored metadata should include all required fields: document_id, source_id, filename, file_path, file_size, created_at, modified_at, file_type, and hash.
**Validates: Requirements 1.6**

**Property 4: Error isolation**
*For any* batch of documents where some are corrupted, processing should complete for all valid documents and log errors for corrupted ones without stopping.
**Validates: Requirements 1.4**

### Embedding and Storage Properties

**Property 5: Embedding completeness**
*For any* set of document chunks, all chunks should receive embeddings through the local model.
**Validates: Requirements 2.3**

**Property 6: Local storage persistence**
*For any* set of embeddings stored, restarting the system and querying the vector store should return the same embeddings with their associated metadata.
**Validates: Requirements 3.2**

**Property 7: Embedding metadata association**
*For any* embedding retrieved from the vector store, it should have complete associated metadata including document_id, chunk_id, source_id, and chunk text.
**Validates: Requirements 3.3**

### Query and Retrieval Properties

**Property 8: Query embedding locality**
*For any* query submitted when using local models, the query should be embedded using the local embedding model without external network calls.
**Validates: Requirements 4.2**

**Property 9: Relevance ranking**
*For any* query with results, the returned chunks should be ordered by descending similarity score.
**Validates: Requirements 4.3**

**Property 10: Conversation history persistence**
*For any* message added to conversation context within a session, retrieving the context should include that message until the session is cleared.
**Validates: Requirements 4.4**

**Property 11: Citation presence**
*For any* response generated, the response should include source document references for all retrieved chunks used in generation.
**Validates: Requirements 4.5, 6.1, 6.2**

**Property 12: Complete source attribution**
*For any* response using multiple document chunks, all source documents should be listed in the citations with their filenames and relevance scores.
**Validates: Requirements 6.4, 6.5**

### Security and Privacy Properties

**Property 13: Offline operation**
*For any* document processing or query operation when using local models, no network requests should be made (verified by network monitoring).
**Validates: Requirements 2.2, 5.2, 8.1, 8.2**

**Property 14: Local storage only**
*For any* data generated (embeddings, indices, metadata), the storage path should be on the local filesystem.
**Validates: Requirements 8.3**

**Property 15: Network-independent operation**
*For any* operation when network connectivity is disabled and using local models, the system should function normally.
**Validates: Requirements 8.4**

**Property 16: Cloud document locality**
*For any* cloud document processed, the document content should be downloaded locally before embedding generation, and no document content should be sent to third-party services beyond the authorized cloud provider.
**Validates: Requirements 11.2, 11.4**

**Property 17: Cloud processing consistency**
*For any* document, whether from local or cloud sources, the embedding and LLM processing pipeline should be identical.
**Validates: Requirements 11.3**

**Property 18: Embedding cache effectiveness**
*For any* cloud document processed twice without modification, the second processing should reuse cached embeddings without re-downloading the document.
**Validates: Requirements 11.5**

**Property 19: Incremental sync efficiency**
*For any* cloud source sync operation, only documents that are new or modified since the last sync should be downloaded and processed.
**Validates: Requirements 11.6**

**Property 20: Offline cloud fallback**
*For any* query when cloud connectivity is unavailable, the system should search previously cached cloud documents without error.
**Validates: Requirements 11.7**

### Multi-Source Properties

**Property 21: Unified search completeness**
*For any* query with multiple configured sources, the default search should return results from all available sources.
**Validates: Requirements 12.2**

**Property 22: Source filtering accuracy**
*For any* query with source filters applied, all returned results should come only from the specified sources.
**Validates: Requirements 12.3**

**Property 23: Source metadata presence**
*For any* search result, the result should include source_id indicating which source the document came from.
**Validates: Requirements 12.4**

**Property 24: Partial source failure resilience**
*For any* query when one source is unavailable, the system should return results from remaining available sources and notify the user of the unavailable source.
**Validates: Requirements 12.6**

### Model Management Properties

**Property 25: Multi-model registration**
*For any* set of model configurations, all valid models should be successfully registered and available for selection.
**Validates: Requirements 10.2, 10.3, 13.1**

**Property 26: Runtime model switching**
*For any* model switch operation, the new model should become active without requiring application restart, and the previous model should be unloaded.
**Validates: Requirements 13.2, 13.3**

**Property 27: Model information completeness**
*For any* registered model, querying model information should return name, type (local/online), size, loaded status, and performance tier.
**Validates: Requirements 13.4**

**Property 28: Query queuing during switch**
*For any* queries submitted during model switching, they should be queued and processed after the switch completes.
**Validates: Requirements 13.5**

**Property 29: Model selection persistence**
*For any* model selected, restarting the application should restore the same model selection.
**Validates: Requirements 13.6**

**Property 30: Model load fallback**
*For any* model that fails to load, the system should fall back to the previously working model and notify the user.
**Validates: Requirements 13.7**

### Online Model Security Properties

**Property 31: Online model consent requirement**
*For any* online model, it should not be usable until explicit user consent is granted.
**Validates: Requirements 14.3**

**Property 32: Online model indication**
*For any* response generated, the response should clearly indicate whether an online or local model was used.
**Validates: Requirements 14.4**

**Property 33: Document access control enforcement**
*For any* query that would access documents with online restrictions when an online model is active, the system should either use a local model or request user permission.
**Validates: Requirements 14.5, 14.6**

**Property 34: Online call audit logging**
*For any* online model API call, an audit entry should be created with timestamp, model_id, query, and accessed document IDs.
**Validates: Requirements 14.7**

**Property 35: Audit dashboard accuracy**
*For any* document processed by an online model, the security dashboard should display that document in the audit history.
**Validates: Requirements 14.8**

**Property 36: Online fallback to local**
*For any* query using an online model when network is unavailable, the system should automatically fall back to a local model.
**Validates: Requirements 14.9**

**Property 37: Audit log purging**
*For any* audit log purge operation, all audit entries should be removed and the security dashboard should reflect the empty state.
**Validates: Requirements 14.10**

### Error Handling Properties

**Property 38: Error logging completeness**
*For any* error during document processing, an error log entry should be created with error type, document_id, timestamp, and error message.
**Validates: Requirements 9.1**

**Property 39: Actionable error messages**
*For any* query failure, the error message returned should be non-empty and include context about what failed.
**Validates: Requirements 9.2**

**Property 40: Model failure guidance**
*For any* LLM or embedding model failure, the error message should include specific troubleshooting steps.
**Validates: Requirements 9.4**

**Property 41: Batch processing under memory pressure**
*For any* large document collection that would exceed memory limits, the system should process documents in batches without crashing.
**Validates: Requirements 9.5**

**Property 42: Memory-bounded processing**
*For any* document ingestion operation, memory usage should not exceed a configured threshold through use of streaming or batching.
**Validates: Requirements 7.4**

### Configuration Properties

**Property 43: Configuration validation**
*For any* invalid configuration file, startup should fail with specific error messages indicating which configuration values are invalid.
**Validates: Requirements 10.4**

**Property 44: Configuration defaults**
*For any* missing optional configuration value, the system should use a documented default value and log a warning.
**Validates: Requirements 10.5**

**Property 45: Progress callback invocation**
*For any* long-running ingestion operation, progress callbacks should be invoked at regular intervals with current progress information.
**Validates: Requirements 7.5**


## Error Handling

### Error Categories

**1. Document Processing Errors**
- Corrupted or unreadable files
- Unsupported file formats
- Extraction failures (e.g., encrypted PDFs)
- Encoding issues

**Strategy**: Log error with document details, continue processing remaining documents, include in IngestResult.errors

**2. Model Errors**
- Model not found or not installed
- Model loading failures (OOM, corrupted weights)
- Inference failures

**Strategy**: Provide clear error messages with installation/troubleshooting steps, fall back to previously working model if available

**3. Storage Errors**
- Vector database corruption
- Disk space exhaustion
- Permission issues

**Strategy**: Detect corruption on load, offer rebuild from source documents, check disk space before operations

**4. Network Errors (Cloud Sources)**
- Authentication failures
- Connection timeouts
- API rate limits

**Strategy**: Fall back to cached data, retry with exponential backoff, clear error messages about which source is unavailable

**5. Memory Errors**
- Out of memory during embedding generation
- Large document collections exceeding RAM

**Strategy**: Batch processing with configurable batch sizes, streaming for large files, memory monitoring with warnings

**6. Configuration Errors**
- Invalid configuration syntax
- Missing required fields
- Invalid model paths

**Strategy**: Validate on startup, provide specific error messages, use defaults where possible with warnings

### Error Recovery Mechanisms

**Vector Database Corruption Recovery**:
```python
def recover_vector_store():
    """Rebuild vector store from source documents"""
    1. Detect corruption (checksum mismatch, load failure)
    2. Prompt user: "Vector database corrupted. Rebuild from source documents?"
    3. If yes:
       - Clear corrupted database
       - Re-ingest all documents from source_metadata
       - Regenerate embeddings
       - Rebuild index
    4. If no: Exit with error
```

**Model Fallback Chain**:
```python
def get_working_model(model_id: str) -> LLMModel:
    """Try to load model with fallback"""
    1. Try to load requested model
    2. If fails and previous_working_model exists:
       - Log error with troubleshooting steps
       - Load previous_working_model
       - Notify user of fallback
    3. If no fallback available:
       - Return error with setup instructions
```

**Batch Processing for Memory Management**:
```python
def process_documents_with_memory_management(docs: List[Document]):
    """Process documents in batches to avoid OOM"""
    1. Monitor current memory usage
    2. Calculate safe batch size based on available memory
    3. Process documents in batches
    4. Clear intermediate results between batches
    5. Persist after each batch (checkpoint)
```

**Cloud Source Resilience**:
```python
def query_with_source_fallback(query: str, sources: List[str]):
    """Query with graceful source failure handling"""
    1. Try to query all requested sources
    2. For each source that fails:
       - Log failure reason
       - Add to unavailable_sources list
       - Continue with remaining sources
    3. Return results from available sources
    4. Include warning in response about unavailable sources
```

### Error Message Guidelines

**Good Error Messages**:
- Specific: "Embedding model 'all-MiniLM-L6-v2' not found at path: /models/"
- Actionable: "Install with: pip install sentence-transformers"
- Contextual: "Failed to process document 'report.pdf' (page 5): Encrypted PDF requires password"

**Bad Error Messages**:
- Vague: "An error occurred"
- Technical jargon: "SIGSEGV at 0x7fff5fbff000"
- No guidance: "Model failed"

### Logging Strategy

**Log Levels**:
- ERROR: Processing failures, model errors, storage errors
- WARN: Fallbacks, missing optional config, performance degradation
- INFO: Document processing progress, model switches, source sync
- DEBUG: Detailed operation traces, timing information

**Log Structure**:
```python
{
    "timestamp": "2024-01-15T10:30:00Z",
    "level": "ERROR",
    "component": "DocumentIngestor",
    "operation": "process_document",
    "document_id": "doc_123",
    "error_type": "ExtractionError",
    "message": "Failed to extract text from encrypted PDF",
    "details": {
        "file_path": "/docs/report.pdf",
        "file_size": 1024000,
        "error": "PDF is encrypted"
    },
    "recovery_action": "Skipped document, continuing with remaining files"
}
```

## Testing Strategy

### Dual Testing Approach

DocBuddy requires both unit tests and property-based tests for comprehensive coverage:

**Unit Tests**: Verify specific examples, edge cases, and error conditions
**Property Tests**: Verify universal properties across all inputs

Together they provide comprehensive coverage where unit tests catch concrete bugs and property tests verify general correctness.

### Property-Based Testing

**Framework**: Use `hypothesis` (Python) for property-based testing

**Configuration**:
- Minimum 100 iterations per property test
- Each test tagged with: `# Feature: doc-buddy, Property N: [property text]`
- Seed-based reproducibility for failed tests

**Example Property Test**:
```python
from hypothesis import given, strategies as st
import pytest

# Feature: doc-buddy, Property 2: Chunk size constraints
@given(st.text(min_size=1, max_size=10000))
def test_chunk_size_constraints(document_text):
    """For any document, all chunks should respect size constraints"""
    chunker = FixedSizeChunker(chunk_size=512, overlap=50)
    chunks = chunker.chunk_text(document_text)
    
    for i, chunk in enumerate(chunks[:-1]):  # All but last
        assert 1 <= len(chunk.text.split()) <= 512
    
    # Last chunk can be smaller
    if chunks:
        assert len(chunks[-1].text.split()) <= 512

# Feature: doc-buddy, Property 13: Offline operation
@given(st.text(min_size=10, max_size=1000))
def test_offline_operation(query_text):
    """For any query with local models, no network calls should be made"""
    with NetworkMonitor() as monitor:
        system = DocBuddySystem(config=local_only_config)
        system.process_query(query_text)
        
        assert monitor.get_call_count() == 0, \
            f"Expected no network calls, but found {monitor.get_calls()}"
```

**Generator Strategies**:
- Documents: Random text with various lengths, formats, encodings
- Queries: Random natural language questions
- Configurations: Valid and invalid config combinations
- File paths: Valid and invalid paths, special characters
- Embeddings: Random vectors of correct dimensionality

### Unit Testing

**Framework**: Use `pytest` (Python)

**Coverage Areas**:

**1. Document Processing**:
- Test each format extractor (PDF, DOCX, TXT, MD)
- Test corrupted file handling
- Test encoding edge cases (UTF-8, Latin-1, etc.)
- Test empty documents
- Test very large documents (>100MB)

**2. Embedding and Storage**:
- Test embedding generation for various text lengths
- Test vector store persistence and loading
- Test similarity search accuracy
- Test metadata association
- Test database corruption detection

**3. Query Processing**:
- Test query embedding
- Test retrieval ranking
- Test filtering by source
- Test conversation context management
- Test empty result handling

**4. Model Management**:
- Test model registration and switching
- Test model loading failures
- Test memory management during switches
- Test fallback behavior
- Test online/offline model selection

**5. Security and Access Control**:
- Test document access restrictions
- Test online model consent flow
- Test audit logging
- Test network isolation
- Test cloud source authentication

**6. Error Handling**:
- Test each error category
- Test recovery mechanisms
- Test error message quality
- Test batch processing under memory pressure
- Test graceful degradation

**Example Unit Tests**:
```python
def test_pdf_extraction():
    """Test PDF text extraction"""
    extractor = PDFExtractor()
    content = load_test_file("sample.pdf")
    result = extractor.extract_text(content, metadata)
    
    assert "expected text" in result.text
    assert result.extraction_method == "pdf"

def test_corrupted_file_handling():
    """Test that corrupted files don't stop processing"""
    ingestor = DocumentIngestor()
    docs = [valid_doc1, corrupted_doc, valid_doc2]
    
    result = ingestor.ingest_all(docs)
    
    assert result.documents_processed == 2
    assert result.documents_failed == 1
    assert len(result.errors) == 1
    assert "corrupted" in result.errors[0].lower()

def test_model_switch_memory_management():
    """Test that old model is unloaded during switch"""
    manager = ModelManager()
    manager.register_model("model1", Model1())
    manager.register_model("model2", Model2())
    
    manager.set_active_model("model1")
    initial_memory = get_memory_usage()
    
    manager.set_active_model("model2")
    
    # Model1 should be unloaded
    assert not manager.get_model("model1").is_loaded
    assert manager.get_model("model2").is_loaded
    
    # Memory should not grow unbounded
    final_memory = get_memory_usage()
    assert final_memory < initial_memory * 1.5

def test_online_model_consent():
    """Test that online models require consent"""
    manager = ModelManager()
    online_model = OpenAIModel(api_key="test")
    manager.register_model("gpt4", online_model)
    
    # Should fail without consent
    with pytest.raises(ConsentRequiredError):
        manager.set_active_model("gpt4")
    
    # Should work with consent
    manager.grant_consent("gpt4")
    assert manager.set_active_model("gpt4")

def test_audit_logging():
    """Test that online calls are logged"""
    logger = AuditLogger(log_path="test_audit.log")
    manager = ModelManager(audit_logger=logger)
    
    # Make online query
    response = manager.generate_response(
        query="test query",
        model_id="gpt4",
        documents=[doc1, doc2]
    )
    
    # Check audit log
    logs = logger.get_logs()
    assert len(logs) == 1
    assert logs[0].model_id == "gpt4"
    assert logs[0].query == "test query"
    assert set(logs[0].documents_accessed) == {"doc1", "doc2"}
```

### Integration Testing

**Test Scenarios**:

1. **End-to-End RAG Pipeline**:
   - Ingest documents → Query → Verify response with citations
   - Test with local models only
   - Test with online models
   - Test with mixed sources (local + cloud)

2. **Multi-Source Queries**:
   - Configure local + SharePoint + Box sources
   - Query across all sources
   - Verify results from all sources
   - Test source filtering

3. **Model Switching During Operation**:
   - Start with model A
   - Submit queries
   - Switch to model B mid-session
   - Verify queries continue working
   - Verify conversation context preserved

4. **Cloud Source Sync**:
   - Initial sync from SharePoint
   - Modify documents in SharePoint
   - Incremental sync
   - Verify only changed documents processed

5. **Offline Fallback**:
   - Process cloud documents
   - Disable network
   - Verify queries still work with cached data
   - Verify appropriate warnings displayed

6. **Security Enforcement**:
   - Configure document restrictions
   - Attempt query with online model
   - Verify restricted documents not sent
   - Verify audit log entries

### Performance Testing

**Benchmarks**:

1. **Ingestion Performance**:
   - Measure time to ingest 1000 documents
   - Target: <10 minutes for 1000 docs (avg 100KB each)
   - Monitor memory usage (should stay <4GB)

2. **Query Performance**:
   - Measure query latency with 1000 documents
   - Target: <5 seconds for similarity search
   - Target: <30 seconds for full response generation (local LLM)

3. **Model Switching Performance**:
   - Measure time to switch between models
   - Target: <10 seconds for model switch
   - Verify memory is released

4. **Incremental Sync Performance**:
   - Measure time to sync 10 changed docs out of 1000
   - Target: <1 minute
   - Verify only changed docs are processed

**Performance Test Example**:
```python
def test_query_performance_at_scale():
    """Test query performance with 1000 documents"""
    system = DocBuddySystem()
    
    # Ingest 1000 test documents
    docs = generate_test_documents(count=1000, avg_size_kb=100)
    system.ingest_documents(docs)
    
    # Measure query time
    queries = generate_test_queries(count=100)
    times = []
    
    for query in queries:
        start = time.time()
        result = system.process_query(query)
        elapsed = time.time() - start
        times.append(elapsed)
    
    avg_time = sum(times) / len(times)
    p95_time = sorted(times)[int(len(times) * 0.95)]
    
    assert avg_time < 5.0, f"Average query time {avg_time}s exceeds 5s target"
    assert p95_time < 10.0, f"P95 query time {p95_time}s exceeds 10s target"
```

### Test Data Management

**Test Document Sets**:
- Small set: 10 documents, various formats, <1MB total
- Medium set: 100 documents, mixed content, ~10MB total
- Large set: 1000 documents, realistic content, ~100MB total
- Edge cases: Empty files, very large files (>50MB), corrupted files, special characters

**Test Queries**:
- Simple factual queries
- Complex multi-document queries
- Queries with no results
- Queries with special characters
- Very long queries (>1000 chars)

**Mock Services**:
- Mock cloud storage APIs (SharePoint, Box, OneDrive)
- Mock LLM APIs (OpenAI, Anthropic)
- Network monitor for offline testing
- Memory monitor for OOM testing

### Continuous Testing

**Pre-commit Checks**:
- Run unit tests
- Run fast property tests (10 iterations)
- Linting and type checking

**CI Pipeline**:
- Full unit test suite
- Full property tests (100 iterations)
- Integration tests
- Performance benchmarks (with historical comparison)
- Security scans

**Release Testing**:
- Full test suite on multiple platforms (Linux, macOS, Windows)
- Large-scale performance tests (10,000 documents)
- Cloud integration tests with real APIs
- Security audit

## Performance Optimization Strategies

### Indexing for Large Collections

**Vector Index Selection**:

For collections up to 1000 documents (~10,000-50,000 chunks):
- **ChromaDB with HNSW**: Good balance of speed and accuracy
- Memory usage: ~500MB for 50,000 384-dim vectors
- Query time: <100ms

For collections over 1000 documents:
- **FAISS with IVF index**: Better scalability
- IVF100: 100 clusters for 50,000-500,000 vectors
- Memory usage: ~1GB for 500,000 384-dim vectors
- Query time: <500ms with 95%+ recall

**Index Configuration**:
```python
# ChromaDB (default, up to 1000 docs)
vector_store = ChromaVectorStore(
    persist_directory="./data/chroma",
    collection_name="documents"
)

# FAISS (for >1000 docs)
vector_store = FAISSVectorStore(
    persist_directory="./data/faiss",
    index_type="IVF100",  # 100 clusters
    metric="cosine"
)
```

### Embedding Generation Optimization

**Batch Processing**:
```python
# Process chunks in batches for efficiency
BATCH_SIZE = 32  # Optimal for most embedding models

def embed_chunks_batched(chunks: List[Chunk]) -> np.ndarray:
    embeddings = []
    for i in range(0, len(chunks), BATCH_SIZE):
        batch = chunks[i:i+BATCH_SIZE]
        batch_texts = [c.text for c in batch]
        batch_embeddings = embedding_model.embed_batch(batch_texts)
        embeddings.append(batch_embeddings)
    return np.vstack(embeddings)
```

**GPU Acceleration**:
- Use GPU for embedding generation if available
- sentence-transformers automatically uses CUDA if available
- 5-10x speedup for batch embedding generation

### Memory Management

**Streaming for Large Files**:
```python
def process_large_document(file_path: Path, chunk_size_mb: int = 10):
    """Process large files in chunks to avoid loading entire file"""
    with open(file_path, 'rb') as f:
        while True:
            chunk = f.read(chunk_size_mb * 1024 * 1024)
            if not chunk:
                break
            process_chunk(chunk)
```

**Lazy Loading**:
- Don't load all document text into memory
- Store only embeddings and metadata in memory
- Load original text on-demand for response generation

**Memory Monitoring**:
```python
import psutil

def check_memory_usage():
    process = psutil.Process()
    memory_mb = process.memory_info().rss / 1024 / 1024
    
    if memory_mb > MEMORY_THRESHOLD_MB:
        # Trigger garbage collection
        gc.collect()
        
        # If still high, switch to batch processing
        if memory_mb > MEMORY_THRESHOLD_MB * 1.2:
            enable_batch_mode()
```

### Caching Strategies

**Embedding Cache**:
```python
# Cache embeddings by content hash
embedding_cache = {
    "hash_of_chunk_text": embedding_vector
}

def get_or_compute_embedding(text: str) -> np.ndarray:
    text_hash = hashlib.sha256(text.encode()).hexdigest()
    
    if text_hash in embedding_cache:
        return embedding_cache[text_hash]
    
    embedding = embedding_model.embed_text(text)
    embedding_cache[text_hash] = embedding
    return embedding
```

**Query Result Cache**:
```python
# Cache recent query results
from functools import lru_cache

@lru_cache(maxsize=100)
def search_cached(query_hash: str, top_k: int) -> List[SearchResult]:
    return vector_store.search(query_embedding, top_k)
```

**Cloud Document Cache**:
- Cache downloaded cloud files locally
- Use file modification time for invalidation
- Configurable cache size limit (default: 1GB)

### Parallel Processing

**Concurrent Document Processing**:
```python
from concurrent.futures import ThreadPoolExecutor, as_completed

def ingest_documents_parallel(documents: List[Document], max_workers: int = 4):
    """Process multiple documents concurrently"""
    with ThreadPoolExecutor(max_workers=max_workers) as executor:
        futures = {
            executor.submit(process_document, doc): doc 
            for doc in documents
        }
        
        results = []
        for future in as_completed(futures):
            try:
                result = future.result()
                results.append(result)
            except Exception as e:
                doc = futures[future]
                log_error(f"Failed to process {doc.filename}: {e}")
        
        return results
```

**Parallel Embedding Generation**:
- Use model's built-in batch processing
- For multiple models: parallel embedding with different models
- Thread-safe embedding model instances

### Query Optimization

**Two-Stage Retrieval**:
```python
def optimized_retrieval(query: str, top_k: int = 5):
    """Two-stage retrieval for better performance"""
    # Stage 1: Fast approximate search for top 50
    candidates = vector_store.search(
        query_embedding, 
        top_k=50,
        approximate=True
    )
    
    # Stage 2: Rerank top 50 to get best 5
    reranked = rerank_results(candidates, query)
    return reranked[:top_k]
```

**Query Preprocessing**:
- Remove stop words for better matching
- Expand abbreviations
- Normalize text (lowercase, remove punctuation)

### Model Optimization

**Model Quantization**:
- Use quantized models (int8, int4) for faster inference
- 2-4x speedup with minimal accuracy loss
- Especially effective for LLMs

**Model Selection by Use Case**:
- Fast queries: Small models (Mistral 7B, Llama2 7B)
- Quality queries: Larger models (Llama2 13B, Mixtral 8x7B)
- Balanced: Medium models with quantization

**Prompt Optimization**:
- Keep prompts concise
- Limit context to most relevant chunks (top 3-5)
- Use system prompts to guide response format

### Monitoring and Profiling

**Performance Metrics**:
```python
@dataclass
class PerformanceMetrics:
    operation: str
    duration_ms: float
    memory_mb: float
    documents_processed: int
    chunks_processed: int
    
    def log(self):
        logger.info(
            f"{self.operation}: {self.duration_ms:.2f}ms, "
            f"{self.memory_mb:.2f}MB, "
            f"{self.documents_processed} docs, "
            f"{self.chunks_processed} chunks"
        )
```

**Profiling Tools**:
- cProfile for CPU profiling
- memory_profiler for memory profiling
- py-spy for production profiling
- Custom timing decorators for key operations

**Performance Targets**:
- Document ingestion: <600ms per document (avg 100KB)
- Embedding generation: <50ms per chunk (batch of 32)
- Vector search: <100ms for 50,000 vectors
- LLM response: <30s for local models, <5s for online models
- Model switching: <10s
- Memory usage: <4GB for 1000 documents

