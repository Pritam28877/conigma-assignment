# Product Requirement Document (PRD): Content Publishing Agent

## 1. Executive Summary
A streamlined **Content Publishing Agent** that orchestrates the lifecycle of a blog post: from drafting to moderation to final publication. This project demonstrates core Temporal concepts (Activities, Retries, Deterministic Logic) in a clean, manageable scope suitable for a 3-hour implementation window.

## 2. User Flow
1.  **Input**: User enters a "Topic" (e.g., "The Future of AI") and an "Author Email" on the frontend.
2.  **Process**: The agent automatically generates content, checks it for safety policy violations, and publishes it if safe.
3.  **Output**: User sees a live progress tracker and receives a final "Published URL" or "Rejection Reason".

## 3. Technical Architecture

### 3.1 Stack
-   **Frontend**: Next.js (App Router) + Tailwind CSS.
-   **Backend**: Temporal Server + Node.js Worker.
-   **Language**: TypeScript.

### 3.2 Workflow: `ContentPublishingWorkflow`
The workflow executes the following sequence:

1.  **Activity 1: `generateContent(topic)`**
    -   *Mock*: Returns a generic paragraph based on the topic.
    -   *Delay*: 2 seconds (simulating LLM latency).
2.  **Activity 2: `checkContentSafety(content)`**
    -   *Mock*: Checks for banned keywords (e.g., "spam").
    -   *Logic*:
        -   If **Unsafe**: Workflow completes immediately with status `REJECTED`.
        -   If **Safe**: Proceed.
3.  **Activity 3: `publishToCMS(content)`**
    -   *Mock*: Returns a fake URL (e.g., `https://blog.com/post-123`).
    -   *Reliability*: **30% Random Failure Rate** to demonstrate Temporal's automatic **Retries**.
4.  **Activity 4: `sendNotification(email, url)`**
    -   *Mock*: Logs email sending.

### 3.3 Data Model

```typescript
interface WorkflowInput {
  topic: string;
  authorEmail: string;
}

interface WorkflowResult {
  status: 'PUBLISHED' | 'REJECTED' | 'FAILED';
  finalUrl?: string;
  rejectionReason?: string;
}
```

## 4. Implementation Steps (3-Hour Plan)

1.  **Setup (15 mins)**: Initialize Monorepo (Next.js + Temporal Worker).
2.  **Temporal Core (45 mins)**: Implement Workflow, Activities, and Worker with Retry Policies.
3.  **Backend Integration (30 mins)**: Create Next.js API route to start workflows and query status.
4.  **Frontend UI (45 mins)**: Build Submission Form and Real-time Status Polling.
5.  **Testing & Polish (15 mins)**: Verify retries and edge cases.
