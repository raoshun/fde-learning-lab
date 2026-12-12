# Product Requirements Document

## 1. Product Overview

### 1.1 Product Name

Frontend Learning Dashboard

### 1.2 Purpose

Frontend Learning Dashboard is a personal application for managing and visualizing the user's journey toward becoming an AI-native Forward Deployed Engineer (FDE).

The application supports two distinct but related objectives:

1. Tracking the development of the product itself.
2. Tracking the user's learning activities and demonstrated proficiency.

The application must not treat product completion as proof of user proficiency.

### 1.3 Target User

The initial target user is a single learner who:

- Has software development and infrastructure experience.
- Has limited practical frontend implementation experience.
- Uses AI coding agents to accelerate development.
- Wants to learn UI/UX and frontend engineering through practical product development.
- Needs to understand what they can do independently and where they still need assistance.

The initial product is single-user and does not require multi-user collaboration.

## 2. Product Goals

The application should enable the user to:

1. Understand current learning progress at a glance.
2. Identify skills that need improvement.
3. Define and manage learning goals.
4. Record learning activities and reflections.
5. Associate practical evidence with skills.
6. Distinguish self-assessed proficiency from evidence-based proficiency.
7. Understand progress over time and decide what to learn next.

## 3. Non-goals

The MVP does not aim to provide:

- A full Learning Management System (LMS).
- Online courses or course hosting.
- Automatic evaluation of all user skills by AI.
- Integration with every external learning platform.
- Multi-user collaboration.
- Complex authentication or role management.
- Automatic GitHub or GitLab activity collection.
- Replacement of GitHub Copilot or other AI coding agents.
- A complete project management system.
- Automated certification of professional competency.

These may be considered in future versions if they support the product goals.

## 4. Primary User Scenarios

### 4.1 Review Learning Status

The user opens the dashboard and wants to understand:

- Overall learning activity.
- Current learning priorities.
- Skills requiring attention.
- Active goals.
- Recent learning activity.
- Recommended next actions.

### 4.2 Review Skill Proficiency

The user selects a skill and wants to understand:

- What the skill means.
- Current self-assessed proficiency.
- Current evidence-based proficiency.
- Target proficiency.
- Assessment history.
- Evidence supporting the current level.
- Remaining gaps.

### 4.3 Manage Learning Goals

The user creates, updates, completes, and archives learning goals.

Each goal should have a clear outcome and, where useful, a target date and related skills.

### 4.4 Record Learning Activities

The user records what they studied or implemented, what they learned, what remains unclear, and what they intend to do next.

### 4.5 Review Assessment Evidence

The user associates practical work, explanations, tests, and other evidence with a skill.

The user can review why a particular evidence-based proficiency level was proposed.

## 5. Functional Requirements

### FR-01: Learning Overview

The application shall provide a dashboard summarizing the learner's current status.

The dashboard should include:

- Active learning goals.
- Current learning priorities.
- Skill proficiency overview.
- Recent learning activities.
- Recent assessment updates.
- Suggested next actions, where available.

The dashboard should prioritize information that helps the user decide what to do next.

### FR-02: Skill Matrix

The application shall provide a list of skills grouped by category.

Each skill shall support:

- Name.
- Description.
- Category.
- Priority.
- Self-assessed proficiency level.
- Evidence-based proficiency level.
- Target proficiency level.
- Assessment status.

The user shall be able to open a skill detail view.

The skill detail view should include:

- Proficiency definitions.
- Current levels.
- Assessment history.
- Related learning goals.
- Related evidence.
- Remaining learning gaps.

The application shall not automatically increase evidence-based proficiency merely because AI-generated code exists.

### FR-03: Learning Goals

The application shall allow the user to:

- Create a learning goal.
- View active goals.
- Edit a goal.
- Change its status.
- Complete or archive a goal.
- Associate a goal with one or more skills.

A learning goal should support:

- Title.
- Description.
- Related skills.
- Status.
- Priority.
- Optional target date.
- Creation and update timestamps.

### FR-04: Learning Journal

The application shall allow the user to record meaningful learning activities.

A journal entry should support:

- Date.
- Title.
- Description or activity summary.
- Related skills.
- What was learned.
- What remains unclear.
- Next action.
- Related evidence.

The user shall be able to create, view, edit, and delete journal entries.

### FR-05: Assessment Evidence

The application shall allow the user to associate evidence with a skill.

Evidence may include:

- Code or implementation references.
- Design artifacts.
- Test results.
- Practical exercises.
- Explanations of technical decisions.
- User feedback.
- Other relevant artifacts.

An evidence record should support:

- Title.
- Description.
- Evidence type.
- Related skill.
- Related learning goal, where applicable.
- Reference or location.
- Date.
- Assessment notes.

The application shall distinguish evidence from an assessment conclusion.

### FR-06: Progress Visualization

The application shall visualize meaningful learning progress.

Potential visualizations include:

- Proficiency by skill.
- Self-assessed versus evidence-based proficiency.
- Progress toward target levels.
- Learning activity over time.
- Goal completion.

Visualizations should help the user understand progress or make decisions.

Avoid charts that look impressive but do not provide useful information.

## 6. User Interface Requirements

### 6.1 Main Navigation

The application should provide the following main navigation:

- Dashboard
- Skills
- Learning Goals
- Learning Journal

Assessment evidence may be accessed through skill details or related learning records.

The navigation structure may be revised if usability testing demonstrates a better approach.

### 6.2 Dashboard Layout

The dashboard should prioritize:

1. Current learning status.
2. Skills requiring attention.
3. Active goals.
4. Recent learning activity.
5. Next recommended action.

The exact layout should be established through information architecture and wireframing before implementation.

### 6.3 Interaction Design

The application should provide:

- Clear navigation and page titles.
- Consistent actions for creating and editing records.
- Visible feedback after successful operations.
- Useful validation messages.
- Confirmation before destructive actions.
- Clear loading, empty, error, and success states.
- Understandable distinctions between self-assessment and evidence-based assessment.

### 6.4 Visual Design

The visual design should prioritize:

- Readability.
- Clear information hierarchy.
- Consistent spacing and typography.
- Understandable status indicators.
- Appropriate use of charts and visual emphasis.
- Responsive layouts.

Avoid unnecessary decorative elements and excessive visual complexity.

### 6.5 Accessibility

Target WCAG 2.2 Level AA.

At minimum, consider:

- Keyboard navigation.
- Visible focus indicators.
- Semantic HTML.
- Accessible names and labels.
- Sufficient text and interface contrast.
- Form error identification.
- Screen-reader-friendly structure.
- Responsive content and controls.

Accessibility should be considered during design and implementation, not added only at the end.

## 7. Logical Data Model

The MVP should support the following logical entities.

### 7.1 Skill

Represents a capability the user wants to develop.

Potential attributes:

- id
- name
- description
- category
- priority
- self_assessed_level
- evidence_based_level
- target_level
- created_at
- updated_at

### 7.2 LearningGoal

Represents a learning objective.

Potential attributes:

- id
- title
- description
- status
- priority
- target_date
- created_at
- updated_at

A goal may be associated with multiple skills.

### 7.3 LearningJournal

Represents a meaningful learning activity or reflection.

Potential attributes:

- id
- title
- activity_date
- description
- learned
- unresolved_questions
- next_action
- created_at
- updated_at

### 7.4 Evidence

Represents an artifact or observation supporting a skill assessment.

Potential attributes:

- id
- title
- description
- evidence_type
- reference
- evidence_date
- assessment_notes
- created_at

### 7.5 AssessmentHistory

Represents a proficiency assessment event.

Potential attributes:

- id
- skill_id
- assessment_type
- previous_level
- proposed_level
- confirmed_level
- evidence_summary
- assessment_date
- notes

### 7.6 Data Model Design Principles

- Keep self-assessed and evidence-based proficiency separate.
- Keep evidence records separate from assessment history.
- Avoid duplicating data unnecessarily.
- Use stable identifiers for relationships.
- Keep the initial model simple enough for the MVP.
- Finalize the physical schema in an architecture document or ADR when the persistence approach is selected.

The logical model above is a requirements-level model, not a finalized database schema.

## 8. Data Integrity and Assessment Trust

The learner retains authority over their self-assessment and learning goals.

The application must:

- Preserve self-assessed and evidence-based levels separately.
- Avoid automatic proficiency increases based only on AI-generated artifacts.
- Make the basis of an evidence-based assessment visible.
- Preserve assessment history when levels change.
- Avoid silently deleting associated learning or assessment records.
- Provide appropriate confirmation for destructive operations.

If an evidence-based assessment is updated, the application should preserve the previous assessment in its history.

## 9. MVP Acceptance Criteria

The MVP is acceptable when the following core capabilities work.

1. The user can open a dashboard and understand the current learning status.
2. The user can view skills grouped by category.
3. The user can view the details and proficiency of an individual skill.
4. The user can distinguish self-assessed and evidence-based proficiency.
5. The user can create, edit, complete, and archive learning goals.
6. The user can create, view, edit, and delete journal entries.
7. The user can associate evidence with skills.
8. The user can review assessment history.
9. Data remains available after the application is reloaded, once persistence is implemented.
10. Core screens and workflows are usable on desktop and mobile layouts.
11. Core user workflows have been manually verified.
12. Appropriate automated tests exist for the implemented scope and risk.

Acceptance criteria may be changed by the Product Owner.

When an acceptance criterion is deferred or removed:
- Identify the affected criterion.
- Explain the resulting limitation or risk.
- Record the decision where appropriate.
- Do not claim the original criterion has been satisfied.

A test that has not been executed must not be reported as passed.

## 10. Development Strategy

Develop the product incrementally.

### MVP-0: Static UI Prototype

Purpose:
- Learn information architecture and basic UI design.
- Explore the visual hierarchy.
- Validate the main navigation and page structure.

Expected capabilities:
- Static dashboard.
- Static skill overview.
- Basic responsive layout.
- Representative sample data.

Persistence and complex interactions are not required at this stage.

### MVP-1: Interactive Dashboard

Purpose:
- Introduce frontend state and interaction.
- Understand React components, Props, and State.

Expected capabilities:
- Interactive navigation.
- Skill details.
- Learning goal operations.
- Journal entry operations.
- Basic progress visualization.

Data may remain in browser memory or another explicitly selected temporary mechanism at this stage.

### MVP-2: Data Persistence

Purpose:
- Understand data modeling and persistence.

Expected capabilities:
- Persistent storage.
- Data validation.
- Reliable create, read, update, and delete operations.
- Appropriate error handling.

The storage approach must be selected through a documented technical decision.

### MVP-3: Quality and Delivery

Purpose:
- Improve reliability and delivery skills.

Expected capabilities:
- Core workflow testing.
- Accessibility review.
- Responsive behavior review.
- Error and edge-case handling.
- Build and deployment process.
- User feedback and improvement.

The stages describe development intent, not an inflexible release sequence. The Product Owner may revise scope and priorities.

## 11. Product and Learning Metrics

Track product progress separately from learning progress.

### 11.1 Product Metrics

Examples:

- Completion of agreed MVP capabilities.
- Successful completion of core workflows.
- Number and severity of known defects.
- Manual and automated verification results.
- Usability feedback.
- Reliability of data persistence.

### 11.2 Learning Metrics

Examples:

- Proficiency changes supported by evidence.
- Skills practiced through actual implementation.
- Ability to explain technical decisions.
- Ability to modify AI-generated code independently.
- Ability to diagnose and resolve defects.
- Ability to design and evaluate UI flows.
- Ability to direct and review AI agents effectively.

Do not use the number of generated lines of code, completed AI tasks, or finished features as direct measures of the learner's proficiency.

## 12. Future Enhancements

Potential future enhancements include:

- AI-assisted learning recommendations.
- Practical assessment exercises.
- GitHub or GitLab evidence integration.
- Learning analytics.
- Automated collection of selected project activity.
- AI-assisted reflection and review.
- Integration with the user's development workflow.

These features are outside the initial MVP unless explicitly added to the agreed scope.