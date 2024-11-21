# Backend TRD
## 1. Background
至上 ESG 網站後端，提供使用者編輯新增網頁內容和權限驗證。

## 2. Objectives
1. 登入
2. 權限管理
3. 文章 JSON 資料 CRUD
4. 審核功能

## 3. Documents & Versions

### 3.1 Specs
- [Website](https://supreme-electronics.github.io)

### 3.2 Versions
|Version|Note|
|--|--|
|0.1.0 | first release|

### 3.3 Terms & Terminology
> Define key terms and terminology relevant to the project.

### 3.4 People
| Name | Role|
|--|--|
|Wells| Backend|
|Charlie| Frontend|
|Tiffany| Designer|

## 4. Scope

1. Github
2. Vercel
3. React
4. Rails
5. Linode

### 4.1 Features

1. 登入
透過 API 進行帳號驗證，若成功會回傳一組 token，以此做為身分驗證。
2. 權限管理
分為兩種角色，admin 和 user

|角色|編輯文章|審核文章|
|--|--|--|
|admin|可|可|
|user|可|不可|

3. 文章 CRUD
4. 審核功能
5. 版本功能

### 4.2 Feature Limitations
1. 版本紀錄不超過 5 版，超過的會 rotate

### 4.3 Excluded Content
> List any content explicitly excluded from the project scope.

## 5. Technical Detail

### 5.1 Architecture
```mermaid
architecture-beta
    group backend(cloud)[Linode]
    group frontend(cloud)[Vercel]

    service db(database)[PostgreSQL] in backend
    service rails(server)[Rails] in backend

    service nextjs(server)[Nextjs] in frontend

    nextjs:R --> L:rails
    rails:T --> B:db
```
### 5.2 Database

```mermaid
erDiagram
    Pages {
        string category
        string thumbnail
    }

    Users {
        string email
        string password
        string name
        string role
    }

    Versions {
        bigint page_id
        string status
        string title
        string en-title
        text summary
        text en-summary
        json content
        json en-content
    }
```

### 5.3 Logical Data Flow

1. User Read Pages
```mermaid
sequenceDiagram
    actor user
    participant Frontend

    user->>Frontend: Get page
```

2. User Update/Delete Pages
```mermaid
sequenceDiagram
    actor user
    participant Frontend
    participant Backend
    participant DB

    user->>Frontend: Go to edit page
    Frontend->>Backend: Get /admin/pages/:id
    Backend->>Frontend: return the lastest version of pages
    user->>Frontend: Update the page
    Frontend->>Backend: PUT /admin/pages/:id
    Backend->>DB: Update the version of the page or create new version
```

3. Admin Approve the changed
```mermaid
sequenceDiagram
    actor admin
    participant Frontend
    participant Backend
    participant DB

    admin->>Frontend: Approve the version
    Frontend->>Backend: PUT /admin/pages/:id/versions/:version_id
    Backend->>DB: Mark the status of the version approved
    Backend->>Frontend: Ask rebuild pages(timing for checking)
    Frontend->>Backend: Get /pages/:id
    Backend->>DB: Query pages with the stable version
    Backend->>Frontend: Return pages information
```

4. Admin Authentication
```mermaid
sequenceDiagram
    actor admin
    participant Frontend
    participant Backend
    participant DB

    admin->>Frontend: Sign in with email and password
    Frontend->>Backend: POST /sessions
    Backend->>DB: Query User
    Backend->>Frontend: Return and store token

    admin->>Frontend: Do something...
    Frontend->>Backend: Call API with token
```

### 5.4 Components

[API doc](https://glaze-transport-98f.notion.site/TRD-1441ee827e22803f854ff6494359ad5c?pvs=4)

### 5.5 Error Handling
1. when user has not logged in, return 401
2. when pages cannot found, return 404

### 5.6 Limitation and Foreseeable Issues
> List any foreseeable limitations and issues that could arise.

### 5.7 Security Checking
> Detail security protocols, checks, and compliance measures.

### 5.8 Timeline and Phasing
| Task | Time |
| --- | --- |
| Infra | 3d |
| 取得 Page ids API | 1d |
| 取得 Page 詳細資料 | 2d |
| 後台取得 Page ids | 2d |
| 後台取得 Page 詳細資料 | 2d |
| 後台建立頁面 | 2d |
| 後台更新頁面 | 2d |
| 後台刪除頁面 | 1d |
| 後台更新審核狀態 | 1d |
| 登入 | 4d |

## 6. Test Plan

### 6.1 Affected Area
> Identify areas of the system affected by testing.

### 6.2 Smoke Test
> Outline the smoke test plan to verify basic functionality.

### 6.3 Integration Test
> Describe the integration tests, focusing on component interactions.

### 6.4 Unit Test
> Detail the unit tests for individual functions and modules.

## 7. Release Plan

### 7.1 Dependencies
> List any external dependencies or prerequisites.

### 7.2 Migration
> Explain any necessary data or system migrations.

### 7.3 Deployment
> Describe the deployment process and environment setup.

### 7.4 Performance Testing
> Outline the performance testing strategy to ensure system reliability.

### 7.5 Monitoring
> Define the monitoring setup for post-release tracking and alerts.

### 7.6 Rollback
> Provide a rollback plan in case of deployment issues.
