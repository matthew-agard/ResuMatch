# Feature Specification: Résumé-Based Job Search MVP

**Feature Branch**: `main`

**Created**: 2026-12-16

**Status**: Approved for implementation planning

**Input**: User brief for a chat-based MVP that processes a résumé and, with the user's consent, finds and ranks relevant jobs from a live job board.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Start or resume a chat (Priority: P1)

As a job seeker, I want a dashboard with my previous conversations so I can start a search
or pick up where I left off.

**Why this priority**: The dashboard gives users a way to enter the workflow and return to it
while processing runs in the background.

**Independent Test**: Open the application with an empty history, start a chat, send a message,
and reopen the chat from the dashboard.

**Acceptance Scenarios**:

1. **Given** an authorized job seeker with no chats, **When** they open the dashboard,
   **Then** they see an empty state and a control to start a chat.
2. **Given** a job seeker with a saved chat, **When** they reopen it from the dashboard,
   **Then** they see the conversation history, any background work in progress, available
   search results, a text box, and a `+` upload control.
3. **Given** the single operator account is configured, **When** another viewer opens
   the application or requests the dashboard, a saved chat, a document, or search results
   directly, **Then** protected content is inaccessible and there is no public sign-up.

### User Story 2 - Upload and classify a résumé (Priority: P1)

As a job seeker, I want to upload a Word or PDF document for use in the chat and get a
search offer when the document is a résumé.

**Why this priority**: A usable résumé supplies the experience, skills, and qualifications
that make the search personal.

**Independent Test**: Upload a résumé, a readable non-résumé, and an unreadable file in
separate trials. Simulate an upload failure. Verify progress, expected notifications,
and what data remains. Reopen the chat and ask a question about the non-résumé document.

**Acceptance Scenarios**:

1. **Given** an open chat, **When** the job seeker uploads an accepted Word or PDF file
   using the `+` control, **Then** an indicator shows that processing is underway and the
   chat remains usable.
2. **Given** a readable résumé, **When** processing completes, **Then** a transient snackbar
   confirms the résumé is ready and the agent separately asks whether to search using it.
3. **Given** a readable non-résumé, **When** classification completes, **Then** the processing
   indicator clears and the file remains available for the agent to use when responding to
   the job seeker's prompts in that chat, including after reopening it. Completion produces
   no snackbar or unsolicited agent message.
4. **Given** an upload fails, **When** the application detects the failure, **Then** a snackbar
   gives the reason where known and an appropriate next step. The application retains a
   minimal database record for monitoring and discards partial files and derived data.
5. **Given** that an upload succeeds but processing fails, **When** the failure is known,
   **Then** a snackbar identifies the processing failure and offers an appropriate next step.
   The application discards the file and any derived data.
6. **Given** a stored résumé and an existing chat, **When** the job seeker removes the résumé,
   **Then** the application confirms removal after the file, searchable content, and extracted
   profile are removed. The chat remains available and a new search cannot use that résumé.

### User Story 3 - Review and open ranked job matches (Priority: P1)

As a job seeker, I want to approve a search, see the opportunities most relevant to my résumé,
and open any listing that interests me.

**Why this priority**: The ranked results let job seekers spend their time evaluating a
shortlist aligned with their qualifications.

**Independent Test**: Resume a chat with a classified résumé and exercise consent, declined
consent, successful results, and an unavailable listing source.

**Acceptance Scenarios**:

1. **Given** the agent has identified a résumé, **When** the job seeker explicitly agrees
   to use that résumé for a search, **Then** a separate background search begins and the agent
   shows a single working indicator until the search succeeds or fails.
2. **Given** a search offer, **When** the job seeker declines or gives an ambiguous answer,
   **Then** no search starts.
3. **Given** a successful search with at least 20 distinct eligible jobs, **When** results
   are ready, **Then** the chat shows the 20 highest-ranked jobs in descending relevance.
   With fewer eligible jobs, it shows the available matches and their count. A successful
   search with zero matches has a distinct empty state.
4. **Given** a displayed match, **When** the job seeker selects it, **Then** they can view
   its available details, including title, employer, and location or work arrangement when
   supplied, and open the original listing.
5. **Given** that LinkedIn cannot support live retrieval for the MVP and a supported
   alternative job board is configured, **When** a search completes, **Then** the results
   come from that live source and identify the board.
6. **Given** that the configured listing source cannot complete a search, **When** the failure
   is known, **Then** the working indicator ends and the chat shows that the search could
   not be completed and offers a retry.

### Edge Cases

- Unsupported, empty, damaged, password-protected, and text-unreadable files have clear
  rejection or processing outcomes. An unreadable document must be distinguishable from
  a successfully read document classified as a non-résumé.
- If more than one résumé appears in a chat, the search offer identifies the résumé it will
  use. If that association is unclear, the agent resolves it before accepting consent.
- Reopening a chat with work in progress shows the appropriate working indicator. Search
  results and search failures remain available. Transient upload snackbars never become
  conversation history or agent prompt context.
- Repeating a consent action for an already-running search does not start a second copy
  of that search.
- Duplicate listings count once. Listings without a usable original link are ineligible.
  A link can still become unavailable after results are shown.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001** The dashboard MUST show an authorized job seeker their own chats, an empty state
  when no chats exist, and a way to start a chat or reopen a saved one.
- **FR-002** New and resumed chats MUST provide a text box for sending a message and a
  `+` upload control. The upload control MUST accept Word and PDF files within the limits
  disclosed to the user and reject unsupported or invalid files.
- **FR-003** On accepting a document, the application MUST process it in the background and
  show an in-progress indicator while processing runs. Processing MUST store the document
  and index its readable content for retrieval by meaning, subject to the lifecycle in
  FR-012.
- **FR-004** Before offering a search, the agent MUST use information retrieved from the
  uploaded document to classify it as a résumé or non-résumé. For a résumé, this processing
  MUST extract the available evidence of professional experience, skills, and qualifications
  used in matching. Missing information MUST remain unknown.
- **FR-005** The application MUST show upload rejections, upload failures, processing failures,
  and successful résumé classifications as transient snackbar notifications. Rejections and
  failures MUST provide an appropriate next step. The application MUST exclude snackbars from
  saved conversation history and the agent's context. Readable non-résumés MUST complete without
  a snackbar or unsolicited agent message. The search offer in FR-006 remains a separate message.
- **FR-006** For a classified résumé, the agent MUST offer a job search and identify the
  résumé it will use. The application MUST start the search only after explicit consent for
  that offer.
- **FR-007** The search MUST run independently in the background after consent. It MUST
  retrieve job listing information and use it alongside the experience, skills, and
  qualifications extracted during résumé classification to assess relevance. The agent MUST
  display one working indicator while the search is queued or running, then clear it when
  results, an empty state, or a failure is shown.
- **FR-008** The released MVP MUST retrieve live job listings from a supported job board.
  LinkedIn is preferred. If LinkedIn cannot support live retrieval for the MVP, the
  application MAY use another supported job board, such as Indeed. The application MUST
  identify the source of each displayed match.
- **FR-009** A successful search MUST show up to 20 distinct eligible jobs with usable
  original listing links, ordered from highest to lowest relevance. The chat MUST distinguish
  a short or empty successful result from a source or search failure.
- **FR-010** The job seeker MUST be able to select a match, see the available listing details,
  and navigate to the original listing. Details MUST be grounded in the retrieved listing.
- **FR-011** The MVP MUST support one authorized operator account. The application MUST
  restrict the dashboard, chats, uploaded files, extracted résumé information, and search
  results to that operator and the services needed to support the workflow. Public sign-up
  and additional user accounts are outside the MVP.
- **FR-012** The application MUST retain each résumé and its derived data until the
  operator removes it. The operator MUST be able to remove the file, searchable content,
  and extracted profile without deleting the chat. Removal MUST make the résumé unavailable
  for future retrieval and searches. The application MUST retain readable non-résumés and
  their searchable content for use in the originating chat. After an upload or processing
  failure, the application MUST discard file contents and any partial, searchable, or
  extracted data. The failed-upload record in FR-013 is retained for monitoring.
- **FR-013** For each detected upload failure, the application MUST retain a database record
  with minimal operational metadata, including when the failure occurred and a failure
  category where known. File contents and derived document data MUST be excluded from
  this record.
- **FR-014** The MVP MUST keep document intake and classification, search consent, job
  matching, and results as distinct capabilities with documented inputs and outcomes
  so future capabilities can reuse the résumé information and match results.

### Key Entities *(include if feature involves data)*

- **Job Seeker** represents the authorized owner of chats and their data.
- **Chat** contains a conversation, search offers, and search results.
- **Uploaded Document** represents the source file, processing state, and classification outcome.
- **Failed Upload Record** retains operational information about an unsuccessful file upload
  to monitor application health.
- **Résumé Profile** holds experience, skills, and qualifications extracted from a classified résumé.
- **Job Search** associates consent for a particular résumé with the status and outcome of a search.
- **Job Match** holds a retrieved listing, its relevance order, available details, and original link.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001** In at least 19 of 20 trials where document processing is still underway two
  seconds after upload, the processing indicator is visible by that time. In each outcome
  test, rejections, failures, and successful résumé classifications produce a snackbar
  excluded from the transcript and agent context. Readable non-résumés produce zero
  snackbars and zero unsolicited agent messages.
- **SC-002** For each controlled search with at least 20 eligible listings, the first 20
  distinct results appear in descending relevance order. Every displayed match opens a
  detail view with an original listing link. Tests with fewer or no eligible jobs show
  the corresponding counts.
- **SC-003** For at least 4 of 5 representative résumé and listing sets, an independent
  reviewer rates at least 4 of the top 5 results as relevant to the résumé's experience,
  skills, and qualifications using a documented evaluation rubric.
- **SC-004** Every verification case demonstrates that declining or withholding consent
  leaves the search unstarted and that an unauthorized viewer cannot open protected data.
- **SC-005** Before release, at least one end-to-end search retrieves live listings from the
  supported job board and identifies their source. All document lifecycle verification cases
  confirm that saved résumés remain available until removal, readable non-résumés can be
  retrieved when responding in their originating chat, and removed or failed documents are
  unavailable for retrieval. Each detected upload failure leaves a database record containing
  only operational metadata.
- **SC-006** In tests of a search that returns matches, returns no matches, or fails, the
  agent shows one working indicator until the corresponding outcome is displayed.

## Assumptions

- The single-operator MVP targets desktop use. Mobile layouts, assistive-technology support,
  résumé customization, cover letter generation, and concurrent-user support are deferred.
- The search flow runs within the chat. Results are for review and navigation to the
  original listing.
- Matching uses the evidence available in the uploaded résumé and retrieved listings.
  The MVP returns fewer than 20 when the search cannot find 20 distinct eligible matches.
- Launch depends on verifying live retrieval from a supported job board. Selection of the
  board and the retrieval approach belong in implementation planning.
- The timing and relevance thresholds are draft acceptance targets. The relevance review uses
  representative résumé and listing sets without requiring additional operator accounts.
