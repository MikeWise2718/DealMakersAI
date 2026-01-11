# Technical Specification: Enhanced Memory Architecture for Smallville

## Overview

This document specifies an enhanced memory architecture for Smallville-style multi-agent simulations, combining the best elements of Hindsight (network separation), Zep (temporal graphs), and A-MEM (memory linking). The architecture is designed specifically for negotiation scenarios but generalizes to any social simulation.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ENHANCED MEMORY SYSTEM                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                        WORLD STATE (Shared)                          │   │
│  │  • Environment facts (locations, objects, states)                    │   │
│  │  • Public events (announced meetings, news)                          │   │
│  │  • Simulation clock                                                  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                    │                                        │
│                    ┌───────────────┼───────────────┐                        │
│                    ▼               ▼               ▼                        │
│  ┌──────────────────────┐ ┌──────────────────────┐ ┌──────────────────────┐ │
│  │   AGENT: Tom         │ │   AGENT: Victoria    │ │   AGENT: Isabella    │ │
│  │   ┌──────────────┐   │ │   ┌──────────────┐   │ │   ┌──────────────┐   │ │
│  │   │ Experiences  │   │ │   │ Experiences  │   │ │   │ Experiences  │   │ │
│  │   ├──────────────┤   │ │   ├──────────────┤   │ │   ├──────────────┤   │ │
│  │   │ Entity Models│   │ │   │ Entity Models│   │ │   │ Entity Models│   │ │
│  │   ├──────────────┤   │ │   ├──────────────┤   │ │   ├──────────────┤   │ │
│  │   │ Beliefs      │   │ │   │ Beliefs      │   │ │   │ Beliefs      │   │ │
│  │   ├──────────────┤   │ │   ├──────────────┤   │ │   ├──────────────┤   │ │
│  │   │ Commitments  │   │ │   │ Commitments  │   │ │   │ Commitments  │   │ │
│  │   └──────────────┘   │ │   └──────────────┘   │ │   └──────────────┘   │ │
│  └──────────────────────┘ └──────────────────────┘ └──────────────────────┘ │
│                                    │                                        │
│                                    ▼                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    TEMPORAL RELATIONSHIP GRAPH                       │   │
│  │  • Cross-agent relationship edges with temporal weights              │   │
│  │  • Information flow tracking                                         │   │
│  │  • Event causality chains                                            │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                    │                                        │
│                                    ▼                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                       RETRIEVAL ENGINE                               │   │
│  │  • Context-aware memory selection                                    │   │
│  │  • Cross-network queries                                             │   │
│  │  • Commitment verification                                           │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Data Structures

### 1. Core Types

```typescript
// Temporal identifier for all memory objects
interface Timestamp {
  day: number;           // Simulation day (1-indexed)
  hour: number;          // 0-23
  minute: number;        // 0-59
  tick: number;          // Internal simulation tick for ordering
}

// Base memory object - all memories inherit from this
interface MemoryObject {
  id: string;                    // Unique identifier (UUID)
  createdAt: Timestamp;          // When this memory was created
  lastAccessedAt: Timestamp;     // For recency calculations
  accessCount: number;           // How often retrieved
  importance: number;            // 1-10 scale (LLM-rated or rule-based)
  embedding: number[];           // Vector embedding for semantic search
  tags: string[];                // Searchable tags
  links: MemoryLink[];           // Connections to other memories
}

// Link between memories (A-MEM inspired)
interface MemoryLink {
  targetId: string;              // ID of linked memory
  relationshipType: LinkType;    // Type of relationship
  strength: number;              // 0-1 confidence/strength
  createdAt: Timestamp;
  metadata?: Record<string, any>;
}

type LinkType =
  | 'RELATES_TO'        // General association
  | 'CAUSED_BY'         // Causal relationship
  | 'LEADS_TO'          // Consequence
  | 'CONTRADICTS'       // Conflicting information
  | 'SUPPORTS'          // Corroborating information
  | 'PROMISES'          // Commitment made
  | 'FULFILLS'          // Promise kept
  | 'VIOLATES'          // Promise broken
  | 'UPDATES'           // Newer version of belief
  | 'MENTIONS'          // References entity/topic
  | 'WITNESSED_BY';     // Other agents present
```

### 2. World State (Shared)

```typescript
interface WorldState {
  // Environment
  locations: Map<string, Location>;
  objects: Map<string, WorldObject>;

  // Time
  currentTime: Timestamp;

  // Public knowledge (all agents can access)
  publicEvents: PublicEvent[];
  announcements: Announcement[];

  // Simulation state
  activeConversations: Conversation[];
  scheduledEvents: ScheduledEvent[];
}

interface Location {
  id: string;
  name: string;
  type: 'home' | 'business' | 'public' | 'private';
  parentId?: string;           // For nested locations (room in house)
  childIds: string[];
  currentOccupants: string[];  // Agent IDs
  state: Record<string, any>;  // e.g., { open: true, temperature: 72 }
}

interface PublicEvent {
  id: string;
  description: string;
  timestamp: Timestamp;
  location?: string;
  visibility: 'public' | 'local';  // Local = only nearby agents
  participants: string[];
}
```

### 3. Agent Memory Networks (Hindsight-inspired)

```typescript
interface AgentMemory {
  agentId: string;

  // Network 1: Personal Experiences
  experiences: ExperienceStore;

  // Network 2: Entity Models (what I know about others)
  entityModels: Map<string, EntityModel>;

  // Network 3: Beliefs (opinions, predictions, trust)
  beliefs: BeliefStore;

  // Network 4: Commitments (promises made/received)
  commitments: CommitmentStore;

  // Planning (kept from Smallville)
  currentPlan: DayPlan;

  // Retrieval cache
  recentlyAccessed: string[];  // LRU cache of memory IDs
}
```

#### 3.1 Experience Store

```typescript
interface ExperienceStore {
  observations: Observation[];
  conversations: ConversationMemory[];
  actions: ActionMemory[];
}

interface Observation extends MemoryObject {
  type: 'observation';
  description: string;          // Natural language description
  location: string;             // Where it happened
  perceivedEntities: string[];  // Who/what was involved
  emotionalValence: number;     // -1 to 1 (negative to positive)
  significance: 'routine' | 'notable' | 'important' | 'critical';
}

interface ConversationMemory extends MemoryObject {
  type: 'conversation';
  participants: string[];
  location: string;
  turns: ConversationTurn[];
  topics: string[];             // Extracted topics
  outcomes: string[];           // What was decided/learned
  sentiment: number;            // Overall conversation sentiment
}

interface ConversationTurn {
  speaker: string;
  utterance: string;
  timestamp: Timestamp;
  intent?: string;              // Extracted intent (inform, request, promise, etc.)
  entities?: string[];          // Mentioned entities
}

interface ActionMemory extends MemoryObject {
  type: 'action';
  action: string;               // What the agent did
  location: string;
  target?: string;              // Object or agent acted upon
  outcome: 'success' | 'failure' | 'partial' | 'unknown';
  consequences?: string[];      // What happened as a result
}
```

#### 3.2 Entity Models

```typescript
interface EntityModel extends MemoryObject {
  type: 'entity_model';
  entityId: string;             // Who this model is about
  entityType: 'agent' | 'organization' | 'object' | 'concept';

  // Core attributes
  name: string;
  description: string;          // Current understanding

  // Relationship to self
  relationship: RelationshipType;
  relationshipStrength: number; // 0-1

  // Trait assessments (updated over time)
  perceivedTraits: TraitAssessment[];

  // Interaction history summary
  interactionCount: number;
  lastInteraction?: Timestamp;
  interactionSentiment: number; // Running average

  // Knowledge about them
  knownFacts: string[];         // Things I know for sure
  knownGoals: string[];         // What I think they want
  knownRelationships: string[]; // Who they know

  // Trust and credibility
  trustScore: number;           // 0-1
  credibilityScore: number;     // 0-1 (do they tell truth?)

  // Version history (for temporal queries)
  history: EntityModelSnapshot[];
}

type RelationshipType =
  | 'stranger'
  | 'acquaintance'
  | 'colleague'
  | 'friend'
  | 'close_friend'
  | 'family'
  | 'rival'
  | 'adversary';

interface TraitAssessment {
  trait: string;                // e.g., "honest", "ambitious", "caring"
  assessment: number;           // -1 to 1
  confidence: number;           // 0-1
  basedOn: string[];            // Memory IDs supporting this assessment
  lastUpdated: Timestamp;
}

interface EntityModelSnapshot {
  timestamp: Timestamp;
  trustScore: number;
  relationshipStrength: number;
  description: string;
  trigger?: string;             // What caused this snapshot
}
```

#### 3.3 Belief Store

```typescript
interface BeliefStore {
  beliefs: Belief[];
  predictions: Prediction[];
  opinions: Opinion[];
}

interface Belief extends MemoryObject {
  type: 'belief';
  category: BeliefCategory;
  content: string;              // Natural language belief
  confidence: number;           // 0-1
  evidence: string[];           // Memory IDs supporting this
  contradictions: string[];     // Memory IDs that conflict

  // Temporal tracking
  formedAt: Timestamp;
  lastReinforced?: Timestamp;
  lastChallenged?: Timestamp;

  // Status
  status: 'active' | 'revised' | 'abandoned';
  supersededBy?: string;        // If revised, what replaced it
}

type BeliefCategory =
  | 'world_state'      // "The store is profitable"
  | 'agent_intent'     // "Victoria wants to close quickly"
  | 'relationship'     // "Tom trusts me"
  | 'prediction'       // "The deal will close"
  | 'self'             // "I am good at negotiation"
  | 'norm';            // "Promises should be kept"

interface Prediction extends MemoryObject {
  type: 'prediction';
  content: string;              // What is predicted
  probability: number;          // 0-1 confidence
  timeframe?: string;           // When it should happen
  resolvedAt?: Timestamp;       // When we found out
  wasCorrect?: boolean;         // If resolved, was it right?
  basedOn: string[];            // Memory IDs
}

interface Opinion extends MemoryObject {
  type: 'opinion';
  subject: string;              // What/who the opinion is about
  subjectType: 'agent' | 'event' | 'proposal' | 'concept';
  stance: number;               // -1 (strongly against) to 1 (strongly for)
  reasoning: string;            // Why I hold this opinion
  publiclyExpressed: boolean;   // Have I told others?
  expressedTo: string[];        // Who knows my opinion
}
```

#### 3.4 Commitment Store

```typescript
interface CommitmentStore {
  promisesMade: Commitment[];
  promisesReceived: Commitment[];
  agreements: Agreement[];
}

interface Commitment extends MemoryObject {
  type: 'commitment';
  direction: 'made' | 'received';

  // Parties
  promisor: string;             // Who made the promise
  promisee: string;             // Who it was made to
  witnesses: string[];          // Who heard it

  // Content
  content: string;              // What was promised
  conditions?: string[];        // Conditions for fulfillment
  deadline?: Timestamp;         // When it should be fulfilled

  // Context
  madeAt: Timestamp;
  madeIn: string;               // Location
  conversationId?: string;      // Link to conversation memory

  // Status tracking
  status: CommitmentStatus;
  statusHistory: CommitmentStatusChange[];

  // Verification
  fulfillmentEvidence?: string[];   // Memory IDs showing fulfillment
  violationEvidence?: string[];     // Memory IDs showing violation
}

type CommitmentStatus =
  | 'pending'           // Not yet due
  | 'due'               // Should be fulfilled now
  | 'fulfilled'         // Successfully kept
  | 'partially_fulfilled'
  | 'violated'          // Broken
  | 'renegotiated'      // Terms changed
  | 'withdrawn'         // Cancelled by promisor
  | 'released';         // Promisee released promisor

interface CommitmentStatusChange {
  from: CommitmentStatus;
  to: CommitmentStatus;
  timestamp: Timestamp;
  reason?: string;
  evidenceId?: string;
}

interface Agreement extends MemoryObject {
  type: 'agreement';
  parties: string[];
  terms: AgreementTerm[];
  status: 'negotiating' | 'agreed' | 'executed' | 'breached' | 'terminated';
  formedAt?: Timestamp;
  relatedCommitments: string[]; // Commitment IDs
}

interface AgreementTerm {
  description: string;
  responsibleParty: string;
  deadline?: Timestamp;
  status: 'pending' | 'met' | 'unmet';
}
```

### 4. Temporal Relationship Graph (Zep-inspired)

```typescript
interface TemporalGraph {
  nodes: Map<string, GraphNode>;
  edges: TemporalEdge[];

  // Indexes for fast queries
  edgesBySource: Map<string, string[]>;
  edgesByTarget: Map<string, string[]>;
  edgesByType: Map<EdgeType, string[]>;
  edgesByTime: TemporalIndex;
}

interface GraphNode {
  id: string;
  type: 'agent' | 'event' | 'topic' | 'location' | 'commitment';
  label: string;
  attributes: Record<string, any>;
}

interface TemporalEdge {
  id: string;
  sourceId: string;
  targetId: string;
  type: EdgeType;

  // Temporal data
  validFrom: Timestamp;
  validTo?: Timestamp;          // Null = still valid

  // Weight/strength over time
  weightHistory: WeightPoint[];
  currentWeight: number;

  // Metadata
  evidence: string[];           // Memory IDs supporting this edge
  createdBy: string;            // Which agent established this
}

type EdgeType =
  // Agent-Agent relationships
  | 'KNOWS'
  | 'TRUSTS'
  | 'WORKS_WITH'
  | 'FRIENDS_WITH'
  | 'OPPOSES'
  | 'NEGOTIATING_WITH'

  // Agent-Event relationships
  | 'PARTICIPATED_IN'
  | 'WITNESSED'
  | 'CAUSED'

  // Information flow
  | 'TOLD'
  | 'LEARNED_FROM'

  // Topic relationships
  | 'INTERESTED_IN'
  | 'EXPERT_IN'
  | 'CONCERNED_ABOUT';

interface WeightPoint {
  timestamp: Timestamp;
  weight: number;
  reason?: string;
}

interface TemporalIndex {
  // Efficient lookup by time range
  getEdgesAt(time: Timestamp): TemporalEdge[];
  getEdgesInRange(from: Timestamp, to: Timestamp): TemporalEdge[];
  getEdgeHistory(edgeId: string): WeightPoint[];
}
```

---

## Memory Operations

### 1. Memory Creation

```typescript
interface MemoryCreator {
  // Create observation from perception
  createObservation(
    agentId: string,
    perception: Perception,
    context: SimulationContext
  ): Promise<Observation>;

  // Create conversation memory from dialogue
  createConversationMemory(
    agentId: string,
    conversation: Conversation,
    context: SimulationContext
  ): Promise<ConversationMemory>;

  // Extract commitments from conversation
  extractCommitments(
    conversation: ConversationMemory,
    context: SimulationContext
  ): Promise<Commitment[]>;

  // Update entity model based on interaction
  updateEntityModel(
    agentId: string,
    targetId: string,
    interaction: MemoryObject,
    context: SimulationContext
  ): Promise<EntityModel>;

  // Generate/update beliefs based on experiences
  synthesizeBelief(
    agentId: string,
    relevantMemories: MemoryObject[],
    context: SimulationContext
  ): Promise<Belief>;
}
```

#### Implementation: Commitment Extraction

```typescript
async function extractCommitments(
  conversation: ConversationMemory,
  context: SimulationContext
): Promise<Commitment[]> {

  const prompt = `
Analyze this conversation for any commitments, promises, or agreements made.

Conversation:
${conversation.turns.map(t => `${t.speaker}: ${t.utterance}`).join('\n')}

For each commitment found, extract:
1. Who made the commitment (promisor)
2. Who it was made to (promisee)
3. What was promised (content)
4. Any conditions mentioned
5. Any deadline mentioned
6. The exact quote where the commitment was made

Return as JSON array:
[{
  "promisor": "name",
  "promisee": "name",
  "content": "what was promised",
  "conditions": ["condition1"] or null,
  "deadline": "when" or null,
  "quote": "exact words used"
}]

If no commitments were made, return empty array: []
`;

  const response = await llm.complete(prompt);
  const extracted = JSON.parse(response);

  return extracted.map(c => ({
    id: generateUUID(),
    type: 'commitment',
    direction: c.promisor === conversation.participants[0] ? 'made' : 'received',
    promisor: c.promisor,
    promisee: c.promisee,
    content: c.content,
    conditions: c.conditions,
    deadline: parseDeadline(c.deadline, context.currentTime),
    witnesses: conversation.participants.filter(
      p => p !== c.promisor && p !== c.promisee
    ),
    madeAt: context.currentTime,
    madeIn: conversation.location,
    conversationId: conversation.id,
    status: 'pending',
    statusHistory: [{
      from: null,
      to: 'pending',
      timestamp: context.currentTime,
      reason: 'Commitment made'
    }],
    importance: rateCommitmentImportance(c.content),
    embedding: await embed(c.content),
    tags: extractTags(c.content),
    links: [{
      targetId: conversation.id,
      relationshipType: 'CAUSED_BY',
      strength: 1.0,
      createdAt: context.currentTime
    }],
    createdAt: context.currentTime,
    lastAccessedAt: context.currentTime,
    accessCount: 0
  }));
}
```

### 2. Memory Retrieval

```typescript
interface MemoryRetriever {
  // Main retrieval function
  retrieve(
    agentId: string,
    query: RetrievalQuery,
    context: SimulationContext
  ): Promise<RetrievalResult>;

  // Specialized queries
  getEntityModel(agentId: string, targetId: string): Promise<EntityModel | null>;
  getActiveCommitments(agentId: string): Promise<Commitment[]>;
  getRelationshipHistory(agentId: string, targetId: string): Promise<TemporalEdge>;
  getBeliefsAbout(agentId: string, topic: string): Promise<Belief[]>;

  // Temporal queries
  getMemoriesAt(agentId: string, time: Timestamp): Promise<MemoryObject[]>;
  getStateAt(agentId: string, targetId: string, time: Timestamp): Promise<EntityModelSnapshot>;
}

interface RetrievalQuery {
  // What we're looking for
  queryText?: string;           // Natural language query
  queryEmbedding?: number[];    // Pre-computed embedding

  // Filters
  memoryTypes?: MemoryType[];   // Which networks to search
  timeRange?: { from: Timestamp; to: Timestamp };
  entities?: string[];          // Must involve these entities
  tags?: string[];              // Must have these tags

  // Ranking weights (override defaults)
  weights?: {
    recency?: number;           // Default: 0.3
    importance?: number;        // Default: 0.3
    relevance?: number;         // Default: 0.4
  };

  // Limits
  maxResults?: number;          // Default: 10
  minScore?: number;            // Default: 0.1
}

interface RetrievalResult {
  memories: ScoredMemory[];
  queryTime: number;            // ms
  totalCandidates: number;

  // Grouped by type for convenience
  byType: {
    experiences?: ScoredMemory[];
    entities?: ScoredMemory[];
    beliefs?: ScoredMemory[];
    commitments?: ScoredMemory[];
  };
}

interface ScoredMemory {
  memory: MemoryObject;
  score: number;
  scoreBreakdown: {
    recency: number;
    importance: number;
    relevance: number;
  };
}
```

#### Implementation: Enhanced Retrieval

```typescript
async function retrieve(
  agentId: string,
  query: RetrievalQuery,
  context: SimulationContext
): Promise<RetrievalResult> {

  const startTime = Date.now();
  const agentMemory = await getAgentMemory(agentId);

  // Get query embedding if not provided
  const queryEmbedding = query.queryEmbedding ||
    await embed(query.queryText);

  // Collect candidate memories from relevant networks
  let candidates: MemoryObject[] = [];

  if (!query.memoryTypes || query.memoryTypes.includes('experience')) {
    candidates.push(...agentMemory.experiences.observations);
    candidates.push(...agentMemory.experiences.conversations);
    candidates.push(...agentMemory.experiences.actions);
  }

  if (!query.memoryTypes || query.memoryTypes.includes('entity')) {
    candidates.push(...Array.from(agentMemory.entityModels.values()));
  }

  if (!query.memoryTypes || query.memoryTypes.includes('belief')) {
    candidates.push(...agentMemory.beliefs.beliefs);
    candidates.push(...agentMemory.beliefs.opinions);
  }

  if (!query.memoryTypes || query.memoryTypes.includes('commitment')) {
    candidates.push(...agentMemory.commitments.promisesMade);
    candidates.push(...agentMemory.commitments.promisesReceived);
  }

  // Apply filters
  if (query.timeRange) {
    candidates = candidates.filter(m =>
      isInRange(m.createdAt, query.timeRange)
    );
  }

  if (query.entities) {
    candidates = candidates.filter(m =>
      hasEntityOverlap(m, query.entities)
    );
  }

  if (query.tags) {
    candidates = candidates.filter(m =>
      query.tags.some(t => m.tags.includes(t))
    );
  }

  // Score candidates
  const weights = {
    recency: query.weights?.recency ?? 0.3,
    importance: query.weights?.importance ?? 0.3,
    relevance: query.weights?.relevance ?? 0.4
  };

  const scored: ScoredMemory[] = candidates.map(memory => {
    const recency = calculateRecency(memory.lastAccessedAt, context.currentTime);
    const importance = memory.importance / 10; // Normalize to 0-1
    const relevance = cosineSimilarity(memory.embedding, queryEmbedding);

    const score =
      weights.recency * recency +
      weights.importance * importance +
      weights.relevance * relevance;

    return {
      memory,
      score,
      scoreBreakdown: { recency, importance, relevance }
    };
  });

  // Sort and filter
  const filtered = scored
    .filter(s => s.score >= (query.minScore ?? 0.1))
    .sort((a, b) => b.score - a.score)
    .slice(0, query.maxResults ?? 10);

  // Update access timestamps
  for (const { memory } of filtered) {
    memory.lastAccessedAt = context.currentTime;
    memory.accessCount++;
  }

  // Group by type
  const byType = {
    experiences: filtered.filter(s =>
      ['observation', 'conversation', 'action'].includes(s.memory.type)
    ),
    entities: filtered.filter(s => s.memory.type === 'entity_model'),
    beliefs: filtered.filter(s =>
      ['belief', 'opinion', 'prediction'].includes(s.memory.type)
    ),
    commitments: filtered.filter(s => s.memory.type === 'commitment')
  };

  return {
    memories: filtered,
    queryTime: Date.now() - startTime,
    totalCandidates: candidates.length,
    byType
  };
}

function calculateRecency(
  memoryTime: Timestamp,
  currentTime: Timestamp
): number {
  // Exponential decay based on simulation hours
  const hoursDiff = timestampToHours(currentTime) - timestampToHours(memoryTime);
  const decayRate = 0.995;
  return Math.pow(decayRate, hoursDiff);
}
```

### 3. Memory Linking

```typescript
interface MemoryLinker {
  // Automatic linking on memory creation
  autoLink(
    newMemory: MemoryObject,
    agentMemory: AgentMemory,
    context: SimulationContext
  ): Promise<MemoryLink[]>;

  // Detect contradictions
  findContradictions(
    memory: MemoryObject,
    agentMemory: AgentMemory
  ): Promise<MemoryLink[]>;

  // Link commitments to evidence
  linkCommitmentEvidence(
    commitment: Commitment,
    evidence: MemoryObject,
    type: 'fulfills' | 'violates' | 'supports'
  ): Promise<MemoryLink>;

  // Track information propagation
  linkInformationFlow(
    info: string,
    source: string,
    recipient: string,
    conversation: ConversationMemory
  ): Promise<void>;
}
```

#### Implementation: Auto-Linking

```typescript
async function autoLink(
  newMemory: MemoryObject,
  agentMemory: AgentMemory,
  context: SimulationContext
): Promise<MemoryLink[]> {

  const links: MemoryLink[] = [];

  // 1. Find semantically similar memories
  const similar = await retrieve(agentMemory.agentId, {
    queryEmbedding: newMemory.embedding,
    maxResults: 5,
    minScore: 0.7
  }, context);

  for (const { memory, score } of similar.memories) {
    if (memory.id !== newMemory.id) {
      links.push({
        targetId: memory.id,
        relationshipType: 'RELATES_TO',
        strength: score,
        createdAt: context.currentTime
      });
    }
  }

  // 2. Check for contradictions with existing beliefs
  if (newMemory.type === 'belief' || newMemory.type === 'observation') {
    const contradictions = await findContradictions(newMemory, agentMemory);
    links.push(...contradictions);
  }

  // 3. Link to mentioned entities
  const entities = extractEntities(newMemory);
  for (const entityId of entities) {
    const entityModel = agentMemory.entityModels.get(entityId);
    if (entityModel) {
      links.push({
        targetId: entityModel.id,
        relationshipType: 'MENTIONS',
        strength: 1.0,
        createdAt: context.currentTime
      });
    }
  }

  // 4. Check if this fulfills/violates any commitments
  if (newMemory.type === 'observation' || newMemory.type === 'action') {
    const commitmentLinks = await checkCommitmentStatus(
      newMemory,
      agentMemory.commitments,
      context
    );
    links.push(...commitmentLinks);
  }

  return links;
}

async function findContradictions(
  memory: MemoryObject,
  agentMemory: AgentMemory
): Promise<MemoryLink[]> {

  const contradictions: MemoryLink[] = [];

  // Get the content to check
  const content = getMemoryContent(memory);

  // Find potentially contradicting beliefs
  const prompt = `
Given this new information:
"${content}"

And these existing beliefs:
${agentMemory.beliefs.beliefs.map((b, i) => `${i + 1}. "${b.content}"`).join('\n')}

Which existing beliefs (if any) are contradicted by the new information?
Return the numbers of contradicted beliefs as JSON array, e.g., [1, 3]
If none are contradicted, return []
`;

  const response = await llm.complete(prompt);
  const contradictedIndexes = JSON.parse(response);

  for (const idx of contradictedIndexes) {
    const belief = agentMemory.beliefs.beliefs[idx - 1];
    if (belief) {
      contradictions.push({
        targetId: belief.id,
        relationshipType: 'CONTRADICTS',
        strength: 1.0,
        createdAt: memory.createdAt,
        metadata: {
          detectedBy: 'auto_link',
          newContent: content,
          oldContent: belief.content
        }
      });
    }
  }

  return contradictions;
}
```

### 4. Commitment Verification

```typescript
interface CommitmentVerifier {
  // Check if commitment should change status
  verifyCommitment(
    commitment: Commitment,
    agentMemory: AgentMemory,
    context: SimulationContext
  ): Promise<CommitmentVerificationResult>;

  // Batch check all pending commitments
  verifyAllPending(
    agentId: string,
    context: SimulationContext
  ): Promise<CommitmentVerificationResult[]>;

  // Handle status change
  updateCommitmentStatus(
    commitment: Commitment,
    newStatus: CommitmentStatus,
    evidence: string[],
    reason: string,
    context: SimulationContext
  ): Promise<void>;
}

interface CommitmentVerificationResult {
  commitment: Commitment;
  shouldUpdate: boolean;
  suggestedStatus?: CommitmentStatus;
  evidence: string[];
  confidence: number;
  reasoning: string;
}
```

#### Implementation: Commitment Verification

```typescript
async function verifyCommitment(
  commitment: Commitment,
  agentMemory: AgentMemory,
  context: SimulationContext
): Promise<CommitmentVerificationResult> {

  // Skip if already resolved
  if (['fulfilled', 'violated', 'withdrawn', 'released'].includes(commitment.status)) {
    return {
      commitment,
      shouldUpdate: false,
      evidence: [],
      confidence: 1.0,
      reasoning: 'Commitment already resolved'
    };
  }

  // Check if deadline passed
  const isPastDeadline = commitment.deadline &&
    isAfter(context.currentTime, commitment.deadline);

  // Search for evidence of fulfillment or violation
  const evidenceQuery = await retrieve(agentMemory.agentId, {
    queryText: `${commitment.promisor} ${commitment.content}`,
    timeRange: {
      from: commitment.madeAt,
      to: context.currentTime
    },
    memoryTypes: ['experience'],
    maxResults: 10
  }, context);

  // Use LLM to evaluate evidence
  const prompt = `
Evaluate whether this commitment has been fulfilled or violated.

COMMITMENT:
- Made by: ${commitment.promisor}
- To: ${commitment.promisee}
- Content: "${commitment.content}"
- Made on: Day ${commitment.madeAt.day}
- Deadline: ${commitment.deadline ? `Day ${commitment.deadline.day}` : 'None specified'}
- Current day: Day ${context.currentTime.day}

RELEVANT EVIDENCE:
${evidenceQuery.memories.map((m, i) =>
  `${i + 1}. [Day ${m.memory.createdAt.day}] ${getMemoryContent(m.memory)}`
).join('\n')}

Based on this evidence, what is the status of the commitment?
Respond with JSON:
{
  "status": "pending" | "fulfilled" | "partially_fulfilled" | "violated",
  "confidence": 0.0-1.0,
  "reasoning": "explanation",
  "evidenceUsed": [1, 3, ...] // which evidence numbers support this
}
`;

  const response = await llm.complete(prompt);
  const evaluation = JSON.parse(response);

  // If past deadline and still pending, likely violated
  if (isPastDeadline && evaluation.status === 'pending') {
    evaluation.status = 'violated';
    evaluation.reasoning += ' (Deadline has passed without fulfillment)';
  }

  return {
    commitment,
    shouldUpdate: evaluation.status !== commitment.status,
    suggestedStatus: evaluation.status,
    evidence: evaluation.evidenceUsed.map(i => evidenceQuery.memories[i - 1]?.memory.id),
    confidence: evaluation.confidence,
    reasoning: evaluation.reasoning
  };
}
```

---

## Integration with Smallville

### 1. Perception → Memory Creation

```typescript
// In Smallville's perception loop
async function processPerception(
  agent: Agent,
  perception: Perception,
  context: SimulationContext
): Promise<void> {

  // Create observation memory (as before)
  const observation = await memoryCreator.createObservation(
    agent.id,
    perception,
    context
  );

  // NEW: Auto-link to existing memories
  const links = await memoryLinker.autoLink(
    observation,
    agent.memory,
    context
  );
  observation.links.push(...links);

  // NEW: Update entity models for perceived agents
  for (const entityId of perception.perceivedEntities) {
    if (entityId !== agent.id) {
      await memoryCreator.updateEntityModel(
        agent.id,
        entityId,
        observation,
        context
      );
    }
  }

  // NEW: Check if this affects any commitments
  const commitmentResults = await commitmentVerifier.verifyAllPending(
    agent.id,
    context
  );

  for (const result of commitmentResults) {
    if (result.shouldUpdate) {
      await commitmentVerifier.updateCommitmentStatus(
        result.commitment,
        result.suggestedStatus,
        result.evidence,
        result.reasoning,
        context
      );

      // Trigger belief update if commitment status changed
      if (result.suggestedStatus === 'violated') {
        await handleBrokenPromise(agent, result, context);
      }
    }
  }

  // Store observation
  agent.memory.experiences.observations.push(observation);
}
```

### 2. Conversation → Memory + Commitment Extraction

```typescript
async function processConversation(
  conversation: Conversation,
  context: SimulationContext
): Promise<void> {

  for (const participantId of conversation.participants) {
    const agent = await getAgent(participantId);

    // Create conversation memory
    const convMemory = await memoryCreator.createConversationMemory(
      participantId,
      conversation,
      context
    );

    // NEW: Extract commitments
    const commitments = await memoryCreator.extractCommitments(
      convMemory,
      context
    );

    // Store commitments with appropriate direction
    for (const commitment of commitments) {
      if (commitment.promisor === participantId) {
        commitment.direction = 'made';
        agent.memory.commitments.promisesMade.push(commitment);
      } else if (commitment.promisee === participantId) {
        commitment.direction = 'received';
        agent.memory.commitments.promisesReceived.push(commitment);
      }

      // Link commitment to conversation
      commitment.links.push({
        targetId: convMemory.id,
        relationshipType: 'CAUSED_BY',
        strength: 1.0,
        createdAt: context.currentTime
      });
    }

    // NEW: Update entity models for conversation partners
    for (const otherId of conversation.participants) {
      if (otherId !== participantId) {
        await memoryCreator.updateEntityModel(
          participantId,
          otherId,
          convMemory,
          context
        );
      }
    }

    // NEW: Update temporal graph
    await temporalGraph.updateRelationship(
      participantId,
      conversation.participants.filter(p => p !== participantId),
      'INTERACTED_WITH',
      convMemory.sentiment,
      context.currentTime
    );

    // Store conversation memory
    agent.memory.experiences.conversations.push(convMemory);
  }
}
```

### 3. Reflection → Belief Synthesis

```typescript
// Enhanced reflection process
async function reflect(
  agent: Agent,
  context: SimulationContext
): Promise<void> {

  // Original Smallville: generate reflections from recent memories
  const recentMemories = await getRecentImportantMemories(agent, context);

  // Generate questions to reflect on (as before)
  const questions = await generateReflectionQuestions(recentMemories);

  for (const question of questions) {
    // Retrieve relevant memories for this question
    const relevant = await memoryRetriever.retrieve(agent.id, {
      queryText: question,
      maxResults: 15
    }, context);

    // NEW: Include entity models and beliefs in reflection
    const entityContext = getRelevantEntityModels(agent, relevant.memories);
    const beliefContext = getRelevantBeliefs(agent, relevant.memories);

    // Generate insight with richer context
    const insight = await generateInsight(
      question,
      relevant.memories,
      entityContext,
      beliefContext,
      context
    );

    // NEW: Determine if this is a belief update or new belief
    const existingBelief = findMatchingBelief(agent, insight);

    if (existingBelief) {
      // Update existing belief
      existingBelief.content = insight.content;
      existingBelief.confidence = insight.confidence;
      existingBelief.evidence.push(...insight.evidence);
      existingBelief.lastReinforced = context.currentTime;

      // Link old to new
      existingBelief.links.push({
        targetId: existingBelief.id,
        relationshipType: 'UPDATES',
        strength: 1.0,
        createdAt: context.currentTime
      });
    } else {
      // Create new belief
      const belief: Belief = {
        id: generateUUID(),
        type: 'belief',
        category: categorizeInsight(insight),
        content: insight.content,
        confidence: insight.confidence,
        evidence: insight.evidence,
        contradictions: [],
        formedAt: context.currentTime,
        status: 'active',
        importance: insight.importance,
        embedding: await embed(insight.content),
        tags: extractTags(insight.content),
        links: [],
        createdAt: context.currentTime,
        lastAccessedAt: context.currentTime,
        accessCount: 0
      };

      // Auto-link and check contradictions
      const links = await memoryLinker.autoLink(belief, agent.memory, context);
      belief.links.push(...links);

      // Handle contradictions
      const contradictions = links.filter(l => l.relationshipType === 'CONTRADICTS');
      if (contradictions.length > 0) {
        await handleBeliefContradiction(agent, belief, contradictions, context);
      }

      agent.memory.beliefs.beliefs.push(belief);
    }
  }

  // NEW: Update entity model summaries based on reflections
  await updateEntitySummaries(agent, context);
}
```

### 4. Planning with Enhanced Context

```typescript
async function generatePlan(
  agent: Agent,
  context: SimulationContext
): Promise<DayPlan> {

  // Get agent summary (as before)
  const summary = await getAgentSummary(agent);

  // NEW: Get active commitments that might affect planning
  const commitments = agent.memory.commitments.promisesMade
    .filter(c => c.status === 'pending' || c.status === 'due');

  // NEW: Get relevant beliefs about today
  const relevantBeliefs = await memoryRetriever.retrieve(agent.id, {
    queryText: `plans for today important tasks`,
    memoryTypes: ['belief'],
    maxResults: 5
  }, context);

  // NEW: Get scheduled events from commitments
  const scheduledFromCommitments = commitments
    .filter(c => c.deadline && isSameDay(c.deadline, context.currentTime))
    .map(c => ({
      description: `Fulfill commitment: ${c.content}`,
      deadline: c.deadline,
      priority: 'high'
    }));

  const prompt = `
${summary}

TODAY'S DATE: Day ${context.currentTime.day}

COMMITMENTS TO FULFILL TODAY:
${scheduledFromCommitments.map(s => `- ${s.description}`).join('\n') || 'None'}

PENDING COMMITMENTS (no specific deadline):
${commitments.filter(c => !c.deadline).map(c => `- ${c.content}`).join('\n') || 'None'}

CURRENT BELIEFS/PRIORITIES:
${relevantBeliefs.memories.map(m => `- ${(m.memory as Belief).content}`).join('\n')}

Based on this context, create a plan for today...
`;

  // Continue with Smallville's planning generation...
  return await generateDayPlanFromPrompt(prompt, agent, context);
}
```

### 5. Dialogue Generation with Commitment Awareness

```typescript
async function generateDialogueResponse(
  agent: Agent,
  conversation: Conversation,
  context: SimulationContext
): Promise<string> {

  // Get conversation partner
  const partnerId = conversation.participants.find(p => p !== agent.id);

  // Get entity model for partner
  const partnerModel = agent.memory.entityModels.get(partnerId);

  // NEW: Get commitments involving this partner
  const relevantCommitments = [
    ...agent.memory.commitments.promisesMade.filter(c =>
      c.promisee === partnerId && c.status === 'pending'
    ),
    ...agent.memory.commitments.promisesReceived.filter(c =>
      c.promisor === partnerId && c.status === 'pending'
    )
  ];

  // NEW: Get beliefs about partner
  const beliefsAboutPartner = agent.memory.beliefs.beliefs.filter(b =>
    b.content.toLowerCase().includes(partnerModel?.name.toLowerCase() || '')
  );

  // Get relevant memories (as before)
  const relevantMemories = await memoryRetriever.retrieve(agent.id, {
    queryText: conversation.turns.slice(-3).map(t => t.utterance).join(' '),
    entities: [partnerId],
    maxResults: 10
  }, context);

  const prompt = `
${await getAgentSummary(agent)}

CONVERSATION PARTNER: ${partnerModel?.name || partnerId}
RELATIONSHIP: ${partnerModel?.relationship || 'unknown'}
TRUST LEVEL: ${partnerModel?.trustScore?.toFixed(2) || 'unknown'}

YOUR BELIEFS ABOUT THEM:
${beliefsAboutPartner.map(b => `- ${b.content}`).join('\n') || 'None specific'}

ACTIVE COMMITMENTS WITH THEM:
${relevantCommitments.map(c =>
  `- ${c.direction === 'made' ? 'You promised' : 'They promised'}: ${c.content}`
).join('\n') || 'None'}

RELEVANT MEMORIES:
${relevantMemories.memories.map(m => `- ${getMemoryContent(m.memory)}`).join('\n')}

CONVERSATION SO FAR:
${conversation.turns.map(t => `${t.speaker}: ${t.utterance}`).join('\n')}

Generate ${agent.name}'s next response. Consider:
- Your relationship and trust level with them
- Any commitments between you
- Your current beliefs and goals
`;

  return await llm.complete(prompt);
}
```

---

## Temporal Queries

### Query Examples

```typescript
// Example queries enabled by the temporal graph

// 1. How has trust evolved?
const trustHistory = await temporalGraph.getEdgeHistory(
  'tom_victoria_trust'
);
// Returns: [{day: 1, weight: 0.3}, {day: 3, weight: 0.5}, ...]

// 2. What did Tom believe about Victoria on Day 2?
const beliefSnapshot = await memoryRetriever.getStateAt(
  'tom',
  'victoria',
  { day: 2, hour: 18, minute: 0 }
);
// Returns: EntityModelSnapshot from that time

// 3. Who knew about the party by Day 3?
const informedAgents = await temporalGraph.query({
  type: 'LEARNED_INFO',
  info: 'valentines_party',
  before: { day: 3, hour: 23, minute: 59 }
});
// Returns: List of agents with timestamps

// 4. Track information spread
const spreadPath = await temporalGraph.getInformationPath(
  'frehsmart_deadline',
  'victoria',  // origin
  'tom'        // destination
);
// Returns: victoria → isabella → tom, with timestamps

// 5. What changed Tom's mind?
const beliefChanges = await queryBeliefChanges('tom', {
  about: 'victoria',
  from: { day: 1 },
  to: { day: 5 }
});
// Returns: List of belief updates with triggering evidence
```

---

## Performance Considerations

### Indexing Strategy

```typescript
interface MemoryIndexes {
  // Vector index for semantic search
  embeddingIndex: VectorIndex;

  // B-tree indexes for filtered queries
  byTimestamp: BTreeIndex<Timestamp, string>;
  byEntity: InvertedIndex<string, string>;
  byTag: InvertedIndex<string, string>;
  byType: InvertedIndex<MemoryType, string>;

  // Graph indexes
  bySourceLink: AdjacencyList;
  byTargetLink: AdjacencyList;
}

// Approximate nearest neighbor for embedding search
interface VectorIndex {
  add(id: string, embedding: number[]): void;
  search(query: number[], k: number): Array<{id: string, score: number}>;
  remove(id: string): void;
}
```

### Caching Strategy

```typescript
interface MemoryCache {
  // Recently accessed memories (LRU)
  recentMemories: LRUCache<string, MemoryObject>;

  // Frequently used entity models
  entityModelCache: Map<string, EntityModel>;

  // Computed embeddings
  embeddingCache: LRUCache<string, number[]>;

  // Query result cache (short TTL)
  queryCache: TTLCache<string, RetrievalResult>;
}
```

### Batch Operations

```typescript
// Batch embedding computation
async function batchEmbed(texts: string[]): Promise<number[][]> {
  // Send multiple texts in single API call
  return await embeddingModel.embedBatch(texts);
}

// Batch memory creation for conversation
async function processConversationBatch(
  conversation: Conversation
): Promise<void> {
  // Extract all memories at once
  const [observations, commitments, entityUpdates] = await Promise.all([
    extractObservations(conversation),
    extractCommitments(conversation),
    extractEntityUpdates(conversation)
  ]);

  // Batch embed all new content
  const allContent = [
    ...observations.map(o => o.description),
    ...commitments.map(c => c.content),
    ...entityUpdates.map(e => e.description)
  ];
  const embeddings = await batchEmbed(allContent);

  // Assign embeddings
  let idx = 0;
  observations.forEach(o => o.embedding = embeddings[idx++]);
  commitments.forEach(c => c.embedding = embeddings[idx++]);
  entityUpdates.forEach(e => e.embedding = embeddings[idx++]);

  // Batch insert
  await memoryStore.insertBatch([...observations, ...commitments]);
}
```

---

## Migration from Smallville

### Phase 1: Add Network Separation (Week 1-2)
1. Create new data structures for EntityModel, Belief, Commitment
2. Migrate existing memory stream entries to appropriate networks
3. Update retrieval to query multiple networks
4. Test: Agents should behave identically

### Phase 2: Add Temporal Tracking (Week 3-4)
1. Add timestamp precision to all memories
2. Implement temporal graph structure
3. Add relationship weight tracking
4. Enable temporal queries
5. Test: "What did X think on Day Y" queries work

### Phase 3: Add Linking (Week 5-6)
1. Implement auto-linking on memory creation
2. Add commitment extraction from conversations
3. Implement contradiction detection
4. Add commitment verification loop
5. Test: Broken promises are detected and affect trust

### Phase 4: Integration Testing (Week 7-8)
1. Run full simulations with new architecture
2. Compare behavior to original Smallville
3. Tune parameters (decay rates, thresholds)
4. Performance optimization
5. Document changes

---

## Configuration

```typescript
interface MemorySystemConfig {
  // Retrieval weights
  retrieval: {
    recencyWeight: number;      // Default: 0.3
    importanceWeight: number;   // Default: 0.3
    relevanceWeight: number;    // Default: 0.4
    recencyDecayRate: number;   // Default: 0.995 per hour
  };

  // Reflection triggers
  reflection: {
    importanceThreshold: number;  // Default: 150
    maxMemoriesPerReflection: number; // Default: 100
    reflectionsPerDay: number;    // Default: 2-3
  };

  // Commitment system
  commitments: {
    verificationInterval: number; // Hours between checks
    autoDetectViolation: boolean; // Check on deadline pass
    violationTrustPenalty: number; // Trust reduction on violation
  };

  // Entity models
  entityModels: {
    snapshotInterval: number;     // Hours between snapshots
    traitUpdateThreshold: number; // Min evidence for trait change
    trustDecayRate: number;       // Trust decay without interaction
  };

  // Performance
  performance: {
    maxMemoriesPerAgent: number;  // Before pruning
    embeddingCacheSize: number;
    queryCacheTTL: number;        // Seconds
  };
}
```

---

## Testing

### Unit Tests

```typescript
describe('CommitmentExtraction', () => {
  it('extracts explicit promises', async () => {
    const conversation = createConversation([
      { speaker: 'Victoria', utterance: 'I promise to keep all employees for 2 years.' }
    ]);

    const commitments = await extractCommitments(conversation, context);

    expect(commitments).toHaveLength(1);
    expect(commitments[0].promisor).toBe('Victoria');
    expect(commitments[0].content).toContain('employees');
    expect(commitments[0].content).toContain('2 years');
  });

  it('detects commitment violations', async () => {
    const commitment = createCommitment({
      promisor: 'Victoria',
      content: 'keep employees for 2 years',
      status: 'pending'
    });

    const evidence = createObservation({
      description: 'Victoria announced layoffs after 6 months'
    });

    const result = await verifyCommitment(commitment, agentMemory, context);

    expect(result.shouldUpdate).toBe(true);
    expect(result.suggestedStatus).toBe('violated');
  });
});

describe('TemporalQueries', () => {
  it('returns correct state at past time', async () => {
    // Setup: Trust was 0.3 on Day 1, 0.7 on Day 5
    await updateTrust('tom', 'victoria', 0.3, { day: 1 });
    await updateTrust('tom', 'victoria', 0.7, { day: 5 });

    const stateDay3 = await getStateAt('tom', 'victoria', { day: 3 });

    expect(stateDay3.trustScore).toBe(0.3); // Should use Day 1 value
  });
});
```

### Integration Tests

```typescript
describe('Full Negotiation Scenario', () => {
  it('tracks promises through negotiation', async () => {
    // Day 1: Victoria makes promise
    await simulateConversation('victoria', 'tom', [
      'I can guarantee 2-year employee retention.'
    ]);

    expect(tom.memory.commitments.promisesReceived).toHaveLength(1);

    // Day 3: Promise is referenced
    const context = await getDialogueContext('tom', 'isabella');
    expect(context).toContain('Victoria promised');

    // Day 5: Promise is reduced
    await simulateConversation('victoria', 'tom', [
      'Actually, corporate can only approve 1 year retention.'
    ]);

    // Commitment should be marked as renegotiated or violated
    const commitment = tom.memory.commitments.promisesReceived[0];
    expect(['renegotiated', 'violated']).toContain(commitment.status);

    // Trust should decrease
    const victoriaModel = tom.memory.entityModels.get('victoria');
    expect(victoriaModel.trustScore).toBeLessThan(0.5);
  });
});
```

---

## Summary

This specification enhances Smallville with:

1. **Hindsight-style network separation**: Facts, experiences, entity models, and beliefs stored separately
2. **Zep-style temporal tracking**: Full history of relationship changes queryable by time
3. **A-MEM-style linking**: Memories connected with typed relationships, enabling promise tracking

Key benefits for negotiation games:
- **Reliable promise tracking**: Commitments extracted and verified automatically
- **Trust dynamics**: Trust updates based on commitment fulfillment
- **Temporal queries**: "What did Tom think on Day 3?" is answerable
- **Contradiction detection**: Agents notice when information conflicts
- **Richer dialogue**: Responses informed by beliefs, commitments, and relationships

The architecture maintains compatibility with Smallville's existing planning and dialogue systems while significantly enhancing memory capabilities.
