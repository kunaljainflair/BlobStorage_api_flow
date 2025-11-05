# 🗂️ Blob Storage API Flow

This document outlines the standard flow for uploading and managing files in **Blob Storage** using **pre-signed URLs** through APIs.

---

## 🧭 Overview

The flow allows clients to upload files directly to Blob Storage without passing large file data through your backend — improving scalability and performance.

---

## ⚙️ Step-by-Step Flow

### **1️⃣ Client → Backend API**
Client requests an upload session by providing file details.

**Request:**
```http
POST /api/files/upload-request
Content-Type: application/json

{
  "fileName": "logo.png",
  "contentType": "image/png"
}
```

---

### **2️⃣ Backend API → Blob Storage**

The backend uses the Blob SDK to generate a **pre-signed URL** for the upload.

**Example (Java):**

```java
blobServiceClient.getBlobContainerClient("uploads")
    .getBlobClient("logo.png")
    .generateSasUrl(Permissions.WRITE, Duration.ofMinutes(5));
```

---

### **3️⃣ Blob Storage → Backend**

Blob Storage returns a pre-signed URL, and the backend passes it back to the client.

**Response:**

```json
{
  "uploadUrl": "https://storage.azure.net/uploads/logo.png?sig=...",
  "fileUrl": "https://storage.azure.net/uploads/logo.png"
}
```

---

### **4️⃣ Client → Blob Storage**

Frontend uploads the file directly to Blob Storage using the pre-signed URL.

**Request:**

```http
PUT https://storage.azure.net/uploads/logo.png?sig=...
Content-Type: image/png

(binary file data)
```

✅ File goes directly to Blob Storage — the backend never handles the file stream.

---

### **5️⃣ Client → Backend (Optional)**

Client notifies backend that the upload succeeded.

**Request:**

```http
POST /api/files/confirm
{
  "fileName": "logo.png",
  "fileUrl": "https://storage.azure.net/uploads/logo.png"
}
```

**Backend stores metadata:**

```json
{
  "fileName": "logo.png",
  "fileUrl": "https://storage.azure.net/uploads/logo.png",
  "uploadedBy": "user123",
  "uploadedAt": "2025-11-05T12:00:00Z"
}
```

---

### **6️⃣ File Retrieval**

Later, clients can:

* Fetch metadata via your backend
* Access files directly (if public)
* Or use an API proxy for secured download

---

## 📊 Component Summary

| Step | Component        | Example Service                   |
| ---- | ---------------- | --------------------------------- |
| 1    | Backend API      | Spring Boot, Node.js              |
| 2    | Blob Service     | Azure Blob / AWS S3 / GCP Storage |
| 3    | Storage URL      | Pre-signed SAS or S3 URL          |
| 4    | Frontend Upload  | Axios, Fetch                      |
| 5    | Metadata Storage | PostgreSQL, MongoDB               |
| 6    | Retrieval        | API or direct blob link           |

---

## 🧩 Architecture Diagram (Mermaid)

```mermaid
flowchart LR
    A[Client Application] -->|Uploads file| B[Backend API]
    B -->|Requests pre-signed URL| C[Blob Storage Service]
    C -->|Returns pre-signed URL| B
    B -->|Returns URL to client| A
    A -->|PUT file via pre-signed URL| C
    A -->|Confirms upload| B
    B -->|Stores metadata in DB| D[(Database)]
    D -->|File accessible through API| A
```

---

## ✅ Key Benefits

* ⚡ Faster uploads (no backend bottleneck)
* 💰 Reduced server cost (direct-to-blob)
* 🔒 Secure access via time-limited URLs
* 🧩 Easy integration with cloud SDKs

---

*Last updated: 2025-11-05*

```

---

✅ You can copy this entire block directly into your `blob-storage-api-flow.md` file — it’s fully formatted and will render beautifully in GitHub, Notion, or any Markdown viewer.
```
