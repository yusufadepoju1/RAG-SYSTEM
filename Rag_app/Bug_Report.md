# BUG REPORT

## Project

AI-Powered E-commerce Product Knowledge Assistant

---

## BUG001

### Title

Unsupported file types are uploaded before validation.

### Severity

High

### Priority

High

### Steps

1. Select a DOCX file.
2. Upload.

### Expected

Application rejects the file before saving it.

### Actual

File is saved before validation.

### Recommendation

Validate file extension before saving.

---

## BUG002

### Title

Duplicate filenames overwrite existing uploads.

### Severity

Medium

### Priority

High

### Recommendation

Generate unique filenames using UUID or timestamps.

---

## BUG003

### Title

Global FAISS vector store is shared across all users.

### Severity

Critical

### Priority

Critical

### Impact

Users may receive answers based on another user's uploaded documents.

### Recommendation

Create separate vector stores per authenticated user or session.

---

## BUG004

### Title

Uploaded documents remain on server indefinitely.

### Severity

Medium

### Recommendation

Delete temporary files after processing or implement scheduled cleanup.

---

## BUG005

### Title

Empty chat questions are accepted.

### Severity

Medium

### Recommendation

Validate empty or whitespace-only input before sending to the LLM.

---

## BUG006

### Title

No upload size restriction.

### Severity

Medium

### Recommendation

Configure Flask maximum upload size.

---

## BUG007

### Title

No loading indicator during embedding generation.

### Severity

Low

### Recommendation

Display a progress spinner while embeddings are being generated.

---

## BUG008

### Title

Password-protected PDFs are not handled gracefully.

### Severity

High

### Recommendation

Catch PDF loading exceptions and display a friendly error.

---

## BUG009

### Title

No rate limiting on chat endpoint.

### Severity

Medium

### Recommendation

Implement API rate limiting to reduce abuse.

---

## BUG010

### Title

Potential hallucinations for unsupported questions.

### Severity

High

### Recommendation

Prompt the model to answer only using retrieved context and respond that information is unavailable when appropriate.