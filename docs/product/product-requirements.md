# Product Requirements Document

## 1. Product Overview

### Product Name

Frontend Learning Dashboard

### Purpose

A personal learning management application that visualizes the user's progress in acquiring frontend development skills.

The application supports the user's journey toward becoming an AI-native Forward Deployed Engineer (FDE).

It is both:

- A practical product developed through AI-assisted engineering.
- A tool used to manage and evaluate the user's own learning.

### Primary User

The initial product is designed for a single user:

A learner with no prior frontend implementation experience who wants to acquire practical frontend development and UI/UX design skills through AI-assisted development.

### Product Vision

Help the learner understand what they have learned, what they can actually do, and what they should learn next.

## 2. Product Goals

The product should:

1. Visualize current skill proficiency.
2. Track learning objectives and milestones.
3. Record learning activities and reflections.
4. Connect practical implementation work with skill development.
5. Make learning gaps and next actions visible.
6. Encourage evidence-based self-assessment.

## 3. Non-Goals

The MVP will not attempt to:

- Become a general-purpose LMS.
- Provide a full online course platform.
- Automatically evaluate all skills using AI.
- Integrate with external learning platforms.
- Provide multi-user collaboration.
- Implement complex authentication and authorization.
- Automatically collect every coding activity from GitHub.
- Replace GitHub Copilot as the primary learning assistant.

These features may be reconsidered after the MVP is validated.

## 4. Core User Scenarios

### Scenario 1: Check Learning Status

As a learner, I want to see my current learning status so that I can understand my progress at a glance.

Expected experience:

- Open the dashboard.
- See overall progress.
- Identify current learning phase.
- See skills that need attention.
- Understand the next recommended action.

### Scenario 2: Review Skill Proficiency

As a learner, I want to see my proficiency in individual skills so that I can identify strengths and weaknesses.

Expected experience:

- Open the skill matrix.
- Select a skill.
- View its current proficiency level.
- Review assessment evidence.
- Understand the next proficiency milestone.

### Scenario 3: Manage Learning Goals

As a learner, I want to manage learning goals and milestones so that I can maintain a clear direction.

Expected experience:

- View current goals.
- Review learning tasks.
- Mark completed tasks.
- Identify upcoming milestones.

### Scenario 4: Record Learning Activities

As a learner, I want to record what I learned and what I struggled with so that I can review my development over time.

Expected experience:

- Create a learning entry.
- Record the topic and date.
- Describe what was understood.
- Record unresolved questions.
- Link related implementation work.
- Define the next action.

### Scenario 5: Review Learning Evidence

As a learner, I want to associate practical results with my skill assessments so that I can distinguish actual proficiency from familiarity with a concept.

Expected experience:

- Open a skill.
- Review its assessment history.
- Inspect related evidence.
- Understand why the current level was assigned.

## 5. MVP Functional Requirements

### FR-01: Learning Overview

Display:

- Current learning phase.
- Total registered learning goals.
- Completed learning goals.
- Skill proficiency summary.
- Recent learning activities.
- Recommended next action.

### FR-02: Skill Matrix

Display skills grouped by category.

Initial categories:

- Product and FDE Skills
- UI/UX Design
- Frontend Development
- Backend and Integration
- Testing and Delivery
- AI-Native Engineering

Each skill must contain:

- Skill name.
- Current proficiency level.
- Target proficiency level.
- Priority.
- Assessment status.
- Evidence references.

Users must be able to view skill details.

### FR-03: Learning Goals

Users must be able to:

- Create learning goals.
- Edit learning goals.
- View goal status.
- Mark goals as completed.
- Associate goals with skills.

Each goal should contain:

- Title.
- Description.
- Related skills.
- Status.
- Target date (optional).
- Completion criteria.

### FR-04: Learning Journal

Users must be able to:

- Create learning entries.
- Edit entries.
- View previous entries.
- Associate entries with skills and goals.

Each entry should contain:

- Date.
- Learning topic.
- Activities performed.
- What was understood.
- Questions or difficulties.
- Next actions.
- Related artifacts (optional).

### FR-05: Assessment Evidence

Users must be able to record evidence associated with a skill.

Evidence types:

- Code implementation.
- Git commit or pull request.
- Design artifact.
- Test result.
- Practical exercise.
- Written explanation.
- User feedback.

An evidence record should contain:

- Title.
- Description.
- Evidence type.
- Reference or URL (optional).
- Date.
- Related skill.

### FR-06: Progress Visualization

Provide simple visualizations:

- Overall skill proficiency.
- Skill distribution by category.
- Learning goal completion.
- Learning activity history.

Avoid visualizations that look impressive but do not help the user make decisions.

## 6. User Interface Requirements

The interface should prioritize clarity, usability, and information hierarchy.

### Main Navigation

Initial navigation:

1. Dashboard
2. Skills
3. Learning Goals
4. Learning Journal

### Dashboard Layout

The dashboard should prioritize:

1. Current learning status.
2. Skill proficiency.
3. Current goals.
4. Recent learning activity.
5. Recommended next action.

### Interaction Principles

- Important information should be visible without excessive navigation.
- Forms should be simple and easy to complete.
- Empty states should explain what the user can do next.
- Loading and error states should be considered.
- Destructive actions should require confirmation.
- The interface should work on desktop and mobile.
- Charts should include understandable labels and values.

### Design Direction

The initial design should be:

- Clean and professional.
- Information-dense but not overwhelming.
- Suitable for a technical learning dashboard.
- Consistent in spacing, typography, and visual hierarchy.
- Accessible and responsive.

Specific colors and visual styles should be decided during the UI design phase.

## 7. Data Requirements

The MVP should support the following logical entities:

### Skill

- id
- name
- category
- description
- current_level
- target_level
- priority
- assessment_status

### LearningGoal

- id
- title
- description
- status
- target_date
- completion_criteria

### LearningJournal

- id
- date
- topic
- activities
- understanding
- difficulties
- next_actions

### Evidence

- id
- title
- description
- type
- reference
- created_at

### Relationships

- A skill can have multiple learning goals.
- A skill can have multiple evidence records.
- A learning journal entry can reference multiple skills.
- A learning goal can reference multiple skills.
- An evidence record can be associated with one or more assessments.

The detailed database schema will be defined separately in `docs/architecture/data-model.md`.

## 8. Assessment and Trust

Skill proficiency must not be automatically increased merely because a feature was implemented by an AI agent.

The application should distinguish:

- Self-assessed proficiency.
- AI-proposed assessment.
- Confirmed proficiency.
- Evidence supporting the assessment.

The learner retains final authority over proficiency updates.

## 9. MVP Acceptance Criteria

The MVP is considered functionally complete when:

1. The dashboard displays the current learning status.
2. The skill matrix displays all initial skill categories.
3. Skill details can be viewed.
4. Learning goals can be created, edited, and completed.
5. Learning journal entries can be created and reviewed.
6. Evidence can be associated with skills.
7. Progress visualizations reflect the stored data.
8. Data remains available after refreshing the application.
9. The interface works on desktop and mobile.
10. Core user flows pass manual and automated browser tests.

## 10. Development Strategy

Implement the product incrementally.

### MVP-0: UI Prototype

- Establish the application structure.
- Implement navigation.
- Create a static dashboard.
- Implement representative skill cards and charts.
- Validate layout and information hierarchy.

### MVP-1: Interactive Dashboard

- Add interactive skill details.
- Implement learning goal management.
- Implement learning journal forms.
- Introduce basic application state.

### MVP-2: Persistent Data

- Introduce data persistence.
- Implement evidence management.
- Connect visualizations to actual data.
- Handle empty and error states.

### MVP-3: Quality and Delivery

- Add automated browser tests.
- Improve accessibility and responsive behavior.
- Conduct usability testing.
- Deploy the application.

## 11. Success Metrics

Evaluate the product using:

### Product Metrics

- Can the user understand their learning status within a short interaction?
- Can the user identify the next learning action?
- Can the user record a learning activity without friction?
- Can the user find evidence supporting a skill assessment?

### Learning Metrics

- Can the user explain the implemented features?
- Can the user independently modify existing components?
- Can the user identify and fix common frontend issues?
- Can the user make and explain basic UI/UX decisions?
- Can the user complete a PoC development cycle with AI assistance?

Product completion and learning achievement must be evaluated separately.

## 12. Future Considerations

Potential future capabilities:

- AI-assisted learning recommendations.
- GitHub integration for implementation evidence.
- Learning analytics and trend visualization.
- Automated assessment exercises.
- AI-generated learning plans.
- Integration with GitHub Copilot workflows.

These capabilities are outside the initial MVP scope and require separate evaluation.