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
    PAGES {
        string title
        string tag
        string thumbnail
        string category
        date data
        text summary
        json content
    }

    USERS {
        string email
        string password
        string name
        string role
    }

```

### 5.3 Logical Data Flow

1. Page CRUD
```mermaid
sequenceDiagram
    actor user
    actor admin
    participant Vercel
    participant Backend
    participant DB

    POS app->>pos-service: get customer info
    pos-service->>open-api: get customer <br/>get user_credit_fulfillment_summary<br/>get member_point_fulfillment_summary
    open-api->>pos-service: return customer<br/>user_credit_fulfillment_summary<br/>member_point_fulfillment_summary
    rect rgba(33,66,99,0.5)
        pos-service->>open-api: get /v1/shoplytics/query_data_service
        open-api->>ec-data-service: get /pos/user_lifetime_profile (TBD)
        ec-data-service->>pos_pg: query pos_stg.pos_report 
        pos_pg->>ec-data-service: return result
        ec-data-service-->>ec-data-service: calculate average
        ec-data-service->>open-api: return user_lifetime_profile
        open-api->>pos-service: return user_lifetime_profile
    end
```

### 5.4 Components
> Detail the different components involved and their specific functions.

### 5.5 Error Handling
> Explain the error-handling mechanisms and strategies for managing failures.

### 5.6 Limitation and Foreseeable Issues
> List any foreseeable limitations and issues that could arise.

### 5.7 Security Checking
> Detail security protocols, checks, and compliance measures.

### 5.8 Timeline and Phasing
> Provide an estimated timeline and phases for project completion.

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
