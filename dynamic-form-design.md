# Dynamic Form Builder & Multi-Step Form System

## Overview

This system consists of two applications:

1. Public Website
   - Renders forms dynamically.
   - Allows users to submit responses.
   - Supports multi-step (multi-page) forms.
   - Supports file and image uploads.

2. Admin Portal
   - Allows administrators to create and manage forms.
   - Configure questions.
   - Upload settings.
   - Manage submissions.
   - Control activation.

This system must be fully dynamic. No hardcoded forms.

---

# Core Architecture Requirements

- Use existing project architecture and patterns.
- Use service layer (no business logic in controllers).
- Use DTOs for API communication.
- All database calls must be async.
- Validate all inputs server-side.
- Follow separation of concerns.

---

# 1. Form Management (Admin Portal)

## 1.1 Form Entity

Each form must include:

- Id
- Title
- Description
- Slug (unique, URL-safe)
- Type (Job, Volunteer, Survey, Custom)
- IsActive (boolean)
- AllowMultipleSubmissions (boolean)
- CreatedAt
- UpdatedAt

### Slug Rules
- Must be unique.
- Lowercase.
- Hyphen-separated.
- Used in public routing: `/forms/{slug}`.

---

# 2. Multi-Page (Multi-Step) Support

Forms must support multiple pages.

Each form contains one or more pages.

## 2.1 FormPage Entity

- Id
- FormId (FK)
- Title
- Description
- DisplayOrder

Rules:
- A form must contain at least one page.
- Pages render sequentially.
- User navigates via Next / Previous.
- Submission occurs only on final page.

---

# 3. Question Management

Questions belong to a specific page.

## 3.1 Question Entity

- Id
- FormPageId (FK)
- Label
- Type
- IsRequired (boolean)
- DisplayOrder
- Placeholder (optional)
- HelpText (optional)

---

## 3.2 Supported Question Types

- Text
- TextArea
- Number
- Email
- Phone
- Date
- Dropdown
- Radio
- Checkbox
- FileUpload
- ImageUpload

---

# 4. Question Options (For Selectable Types)

Applicable for:
- Dropdown
- Radio
- Checkbox

## QuestionOption Entity

- Id
- QuestionId (FK)
- Label
- Value
- DisplayOrder

---

# 5. File & Attachment Support

## 5.1 File Upload Question Types

### FileUpload
- Accepts documents (PDF, DOCX, etc.)
- Configurable max file size.
- Configurable allowed extensions.

### ImageUpload
- Accepts image types only (JPG, PNG, WEBP).
- Optional image preview.

---

## 5.2 File Storage Requirements

The system must:

- Store files securely (local storage or configured provider).
- Store metadata in database.
- Generate unique filenames.
- Never expose raw storage paths.
- Validate file size and type server-side.

---

## 5.3 File Metadata Entity

## UploadedFile

- Id
- SubmissionId (FK)
- QuestionId (FK)
- OriginalFileName
- StoredFileName
- FilePath
- ContentType
- FileSize
- UploadedAt

---

# 6. Public Form Rendering

## 6.1 Routing

Forms must be accessible via:


Examples:
- /forms/job-application
- /forms/volunteer-signup
- /forms/customer-survey

---

## 6.2 Public Loading Flow

When visiting `/forms/{slug}`:

1. Frontend extracts slug.
2. Calls:


3. Backend:
- Returns form if IsActive = true.
- Returns 404 otherwise.
4. Frontend dynamically renders:
- Pages in order.
- Questions in order per page.

---

# 7. Multi-Step Form Behavior

Frontend must:

- Show one page at a time.
- Validate required fields per page before allowing Next.
- Maintain state across steps.
- Allow back navigation.
- Only submit after final step.

Submission must include all answers across all pages.

---

# 8. Submission Handling

## 8.1 Submission Endpoint


Must support:
- Standard answers
- File uploads (multipart/form-data)

---

## 8.2 Submission Data Model

## FormSubmission

- Id
- FormId
- SubmittedAt
- IpAddress (optional)
- UserAgent (optional)

## Answer

- Id
- SubmissionId
- QuestionId
- Value (nullable for file types)

File answers must reference UploadedFile records.

---

## 8.3 Validation Rules

Backend must:

- Ensure form exists and is active.
- Validate required questions across all pages.
- Validate file types and size.
- Reject invalid submissions with 400.

Never trust frontend validation alone.

---

# 9. Admin Submission Management

Admin must be able to:

- View submissions by form.
- View submissions grouped by date.
- View answers per submission.
- Download uploaded files.
- Filter submissions.
- Export submissions (optional enhancement).

---

# 10. Security Requirements

- Admin endpoints require authentication.
- Public endpoints must not expose inactive forms.
- File uploads must:
  - Validate content type.
  - Validate file size.
  - Sanitize filenames.
  - Prevent path traversal.
- Protect against overposting.
- Enforce server-side validation.

---

# 11. Error Handling

Public:
- 404 for missing or inactive form.
- 400 for invalid submission.
- Clear validation errors.

Admin:
- Clear validation errors on creation/edit.

---

# 12. Non-Functional Requirements

- Use async/await for all database operations.
- Follow existing architectural patterns.
- Use DTOs.
- Keep controllers thin.
- Use services for business logic.
- Ensure clean separation between public and admin logic.

---

# 13. Optional Enhancements

- Conditional questions.
- Auto-save progress.
- Draft submissions.
- Email notification on submission.
- CAPTCHA integration.
- Form versioning.
- Submission analytics.

---

# Implementation Expectations

The implementation must:

- Integrate with existing project structure.
- Use existing framework versions.
- Follow project naming conventions.
- Maintain scalability.
- Be production-quality.
- Avoid code duplication.

---

# Implementation Status

## Completed

### Phase 1: Models + Firestore Services
- [x] `IForm`, `IFormCreate`, `IFormUpdate` interfaces
- [x] `IFormPage`, `IFormPageCreate` interfaces
- [x] `IQuestion`, `IQuestionCreate` interfaces with all 11 question types
- [x] `IQuestionOption`, `IQuestionOptionCreate` interfaces
- [x] `IFormSubmission`, `IAnswer`, `IUploadedFile` interfaces
- [x] `IFormComplete`, `IFormPageComplete`, `IQuestionComplete` nested read models
- [x] `FormType` and `QuestionType` enums
- [x] Admin `FormService` with full CRUD (forms, pages, questions, options, submissions)
- [x] OSM_Website `FormService` (read-only + submit with file uploads)
- [x] Firebase Storage provider added to both app configs

### Phase 2: Admin Form Builder (Drag-and-Drop)
- [x] Lazy-loaded routes: `/forms`, `/forms/new`, `/forms/:formId/edit`, `/forms/:formId/submissions`
- [x] `FormList` - table of all forms with actions (edit, toggle active, delete, view submissions)
- [x] `FormEditor` - main editor shell with sidebar + main canvas layout
- [x] `FormMetadataPanel` - create/edit form title, slug, type, active status, multiple submissions
- [x] `PageTabBar` - draggable page tabs with add/delete/reorder (CDK DragDrop)
- [x] `QuestionTypePalette` - grid of clickable question type tiles
- [x] `QuestionCanvas` - drop zone with drag-to-reorder questions (CDK DragDrop)
- [x] `QuestionCard` - expand/collapse question editor (label, type, required, placeholder, help text)
- [x] `OptionListEditor` - inline options editor for Dropdown/Radio/Checkbox with drag reorder
- [x] `FormSubmissions` - expandable submission list with answers and file metadata
- [x] Nav-bar updated with "Forms" link
- [x] Auth guard on all form builder routes

### Phase 3: Public Form Rendering (OSM_Website)
- [x] Route: `/forms/:slug` (lazy-loaded)
- [x] `FormRenderer` - multi-step orchestrator with dynamic FormGroup per page
- [x] `FormPageStep` - renders a single page's questions
- [x] `QuestionField` - dynamic field renderer for all 11 question types
- [x] `FormProgressBar` - step indicator (step N of M)
- [x] `FormSuccess` - confirmation page with "submit another" option
- [x] `FormNotFound` - 404 page for missing/inactive forms
- [x] Per-page validation before navigation
- [x] File upload with image preview for ImageUpload type
- [x] Checkbox multi-select support

### Phase 4: File Uploads + Submission Handling
- [x] Firebase Storage upload with progress tracking (OSM_Website FormService)
- [x] Filename sanitization and unique storage paths
- [x] File size and content type validation
- [x] Admin `FileUploadService` for download URLs
- [x] Batch answer creation with `writeBatch`
- [x] Form active status re-verification before submission

### Architecture Decisions
- **Firestore subcollections** for forms > pages > questions > options (scoped queries, independent access)
- **Top-level submissions collection** (independent querying/pagination, not nested under forms)
- **Angular CDK DragDrop** for drag-and-drop (built into Angular, no extra library)
- **Angular Signals** for all reactive state (matching existing project patterns)
- **Slug uniqueness** enforced via Firestore query (with transaction support available)
- **File storage path**: `form-uploads/{submissionId}/{questionId}/{timestamp-sanitized-name}`

### File Summary
- ~45 new files created across both apps
- 5 existing files modified (app.config.ts x2, app.routes.ts x2, nav-bar.ts)
- 1 npm package already present (@angular/cdk)

## Not Yet Implemented (Optional Enhancements)
- [ ] Conditional questions
- [ ] Auto-save progress
- [ ] Draft submissions
- [ ] Email notification on submission
- [ ] CAPTCHA integration
- [ ] Form versioning
- [ ] Submission analytics
- [ ] Firestore Security Rules (must be configured in Firebase Console)
- [ ] Submission export (CSV/Excel)
- [ ] Submission filtering by date range

