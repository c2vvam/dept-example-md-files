# AI Matching Service
---

## 1. Overall Flow

```mermaid
flowchart TD
    A[Main Service Page] --> B(AI Matching Page)
    B -->|Allows users to view the list and select a room to enter before proceeding with matching.| H(Group Waiting Room List)
    B --> C(Needs Input Window)
    C --> D(Selection Provider Window)
    D -->|When the user accepts the match| E(Move to the waiting room for matched users)
    E --> G(Move to the group chat room)
    C -->|When no suitable group exists| F(Registration Completion Window)
```

- **The path directly entering from H (Group Waiting Room List)** and **the path matched by LLM through C→D** can merge into the same group. Since this means both paths can fill up the capacity simultaneously, both paths must perform "capacity revalidation at the time of joining" (→ Refer to 8. Concurrency Handling).

---

## 2. Detailed Specifications by Page

### 2.1 Needs Input Window
Input Items:
1. Type: [MASKED]
2. Details: Free text
   - Character limit required (Suggestion: [MASKED])
3. Number of People: [MASKED]

Additional definitions required:
- Edit/Cancellation is possible after submission until matching starts. Free editing is allowed before matching starts; only cancellation is allowed after entering the matching pipeline.
- Matching **Request** Limitation — To prevent confusion caused by duplicate matching requests / duplicate group participation.
  - **Limitation Condition**: If there is an active state ([MASKED]) among the user's existing needs, or if the user is currently joined in a waiting room ([MASKED]) (group status is [MASKED]), submitting new needs will be blocked.

### 2.2 Selection Provider Window
- Exposing groups determined by LLM.
- Information to display on the card: Group title, tags, current/maximum capacity, etc. (Strictly limit the exposure of sensitive information like scores).
- Users can accept/reject each card.
- If rejected -> Transition to the Registration Completion Window, register the needs in the DB, and transition to the matching waiting state.
- Capacity revalidation at acceptance: After showing the choices, the group might have already closed in the meantime. Upon clicking accept, the server must re-verify the capacity and, if closed, provide guidance and execute fallback processing.
- **Timeout on Abandonment/Neglect**: If the user leaves without making an accept/reject decision for a certain period of time ([MASKED]) after the choices are provided, resulting in a timeout, the system will automatically treat it as a rejection and transition the corresponding needs to the matching waiting state ([MASKED]).

### 2.3 Matching Waiting Room
- Blur actual information of other users.
  - Profile photos are blurred, nicknames are partially masked (apply consistent masking rules considering privacy protection and nickname readability), while types, tags, and capacity status are fully exposed.
- Provide a "Leave" button.
  - Group-side processing: Decrease member count, immediately reset the waiting timer.
  - Return to the Needs Input Window + retain the existing needs data to let the user choose whether to put it back into the matching pipeline.
  - The user who left is allowed to re-enter the same group.
  - Re-expose in the Group Waiting Room List once the capacity decreases and recruitment becomes possible again (appropriately revert the group status).
  - **Abandonment Recovery Constraint**: The group status restoration policy on abandonment only applies when a user leaves during the stage before the final confirmation and complete transition (i.e., [MASKED] state).

### 2.4 Group Waiting Room List
- Sorting: Nearing capacity limit -> Newest created.
- Groups that are full are automatically excluded from the list.

### 2.5 Registration Completion Window
- Provide a guidance message and notify via in-app notifications.
- Registration cancellation is possible.


## 3. Matching Pipeline Details

### 3.1 Filtering
- Extract only the waiting rooms that match a specific category as candidates.

### 3.2 LLM Decision
- LLM Model: Use [MASKED]
- Determine matching suitability based on the filtered candidates.
  - Semantic similarity of the details (e.g., matching purpose/interests).
  - Whether there are conflicts if constraints are mentioned.
- Candidate extraction method: LLM directly ranks them based on the candidate waiting room information.
- LLM Response Format
  ```json
  [MASKED]
  ```
- Fallback policy on LLM call failure/timeout: Perform retry -> Appropriate fallback processing on failure.

### 3.3 Automatic Group Title/Tag Generation
- When a new waiting room is created due to match failure, analyze details using LLM to automatically generate the title/tags and save them to the DB.
- Fallback processing on generation failure.
- Action upon detecting inappropriate content (→ Refer to 10. Safety Policy).

---

## 4. Data Model

Standard data model design adjusted to fit Django ORM specifications during implementation. (Implemented distributively in [MASKED] and [MASKED] apps)

**Profile (Extension of existing [MASKED] app)**
Migrate the following additional fields into the existing Profile model ([[MASKED]/models.py]([MASKED])).
* Points to the Django default User model in a 1:1 relationship.

| Field | Type | Description |
|---|---|---|
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |

**Need (Needs request - [MASKED] app)**
* Security compliance: The `[MASKED]` field is not bound from client input, and `[MASKED].[MASKED]` is strictly enforced.

| Field | Type | Description |
|---|---|---|
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |

**Group (Waiting Room - [MASKED] app)**
* `[MASKED][MASKED][MASKED]` and `[MASKED]` are not redundantly stored as DB columns, but are queried dynamically based on `[MASKED]` using property functions within the model.

| Field | Type | Description |
|---|---|---|
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |

**GroupMember (Waiting Room Participation Relationship - [MASKED] app)**
* For accuracy and concurrency in real-time waiting room capacity status, data is physically deleted (Hard Delete) instead of soft deleted (Soft Delete) when a member leaves (Leave).
* Declare a composite unique constraint (`[MASKED]`) for `[MASKED]` and `[MASKED]` to prevent duplicate participation.

| Field | Type | Description |
|---|---|---|
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |
| [MASKED] | [MASKED] | [MASKED] |

---

## 5. Definition of State Values

- **State value details**: [MASKED]

---

## 6. Match Completion Determination & Timer Logic (Detailed)

- **Timer and match determination logic**: [MASKED]

---

## 7. Group Size

- **Group size criteria**: [MASKED]

---

## 8. Concurrency Handling (New — Mandatory)

- Apply concurrency handling to prevent exceeding group capacity and perform revalidation at acceptance.

---

## 9. Notification Policy

- Define policy for sending notifications upon match completion, member changes, and room closing.

---

## 10. Safety and Moderation Policy

- Apply input content filtering and restrictions on registering inappropriate content.

---

## 11. Non-functional Requirements

- Define non-functional requirements such as real-time performance levels, user scale, and UX handling of LLM response latency.
- **LLM Asynchronous Matching Wait Flow**: Apply asynchronous processing to resolve LLM analysis delay ([MASKED]).

---

## 12. Required API Endpoints (Draft)

- **Endpoint specifications**: [MASKED]