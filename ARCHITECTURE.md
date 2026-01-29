# Profit Stream Diagnostic - HubSpot Integration Architecture

**Architecture Type:** HubSpot Form + Workflow + Custom Objects
**Key Innovation:** Single reusable JSON transport field (`temp_data_transport_json`)
**Date:** 2026-01-08

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Data Flow](#data-flow)
3. [Components](#components)
4. [HubSpot Configuration](#hubspot-configuration)
5. [React App Integration](#react-app-integration)
6. [Workflow Design](#workflow-design)
7. [Security & Validation](#security--validation)
8. [Future Extensibility](#future-extensibility)

---

## Architecture Overview

This architecture uses HubSpot's native features (Forms + Workflows + Custom Objects) to capture diagnostic data without polluting contact properties.

### Key Design Principles

1. **No Contact Property Pollution** - Only 1 temporary transport field on contacts
2. **Clean Data Model** - Diagnostic data lives in Custom Objects (separate from contacts)
3. **All HubSpot Native** - No external tools (Zapier, etc.) required
4. **Reusable Pattern** - Transport field can be used for future assessments
5. **Sales-Friendly** - Workflows allow sales team to customize automation

### Architecture Summary

```mermaid
graph TB
    A[React App - Diagnostic Survey] -->|User Completes| B[Calculate Results]
    B -->|Email Provided?| C{Has Email}
    C -->|No| D[Show Results Only<br/>No Storage]
    C -->|Yes| E[Submit HubSpot Form]
    E -->|Fields: email + temp_data_transport_json| F[HubSpot Form]
    F -->|Creates/Updates| G[Contact Record]
    G -->|Triggers| H[HubSpot Workflow]
    H -->|Action 1| I[Parse JSON Transport Field]
    I -->|Action 2| J[Create Custom Object<br/>Profit Stream Assessment]
    J -->|Action 3| K[Associate Object with Contact]
    K -->|Action 4| L[Clear temp_data_transport_json]
    L -->|Complete| M[Contact: Clean<br/>Custom Object: Full Data]

    style D fill:#fee
    style M fill:#efe
    style G fill:#fef
    style J fill:#eff
```

---

## Data Flow

### High-Level Flow

```mermaid
sequenceDiagram
    participant User
    participant ReactApp as React App
    participant HubSpotForm as HubSpot Form API
    participant Contact as Contact Record
    participant Workflow as HubSpot Workflow
    participant CustomObject as Custom Object

    User->>ReactApp: Completes 7 questions
    ReactApp->>ReactApp: Calculate scores & category
    User->>ReactApp: Provides email (optional)

    alt Email Provided
        ReactApp->>ReactApp: Package data as JSON
        ReactApp->>HubSpotForm: Submit form<br/>(email + temp_data_transport_json)
        HubSpotForm->>Contact: Create/Update contact<br/>(2 properties)
        Contact->>Workflow: Trigger: Form submission
        Workflow->>Workflow: Parse JSON from temp field
        Workflow->>CustomObject: Create assessment object<br/>(15 properties)
        Workflow->>CustomObject: Associate with contact
        Workflow->>Contact: Clear temp_data_transport_json
        Workflow-->>User: Optional: Send email/notification
    else No Email
        ReactApp->>User: Show results only<br/>(No storage)
    end
```

### Data Structure Flow

```mermaid
graph LR
    A[Survey Responses] -->|Package| B[JSON Object]
    B -->|Submit| C[Contact Property:<br/>temp_data_transport_json]
    C -->|Workflow Parse| D[Custom Object Properties]
    C -->|Workflow Clear| E[Empty Field]

    D --> F[category: C]
    D --> G[archetype: The Cost Guardian]
    D --> H[score_cost: 12]
    D --> I[score_market: 8]
    D --> J[+ 10 more properties]

    style C fill:#ffd
    style E fill:#dfd
    style D fill:#ddf
```

---

## Components

### 1. Contact Properties (Minimal)

Only **2 properties** used for diagnostic integration:

| Property | Type | Purpose | Permanent? |
|----------|------|---------|------------|
| `email` | Email | Contact identifier | ✅ Yes (standard) |
| `temp_data_transport_json` | Multi-line text | Transport field for structured data | ❌ Cleared after workflow |

**Result:** No permanent diagnostic clutter on contact records.

### 2. Custom Object: Profit Stream Assessment

All diagnostic data lives here (separate from contact):

```mermaid
erDiagram
    CONTACT ||--o{ PROFIT_STREAM_ASSESSMENT : "has completed"
    CONTACT {
        string email PK
        string firstname
        string temp_data_transport_json "temporary"
    }
    PROFIT_STREAM_ASSESSMENT {
        string id PK
        datetime assessment_date
        string category "C/M/V/R/S"
        string archetype
        number score_cost
        number score_market
        number score_value
        number score_reactive
        number score_systemic
        number q1_answer
        number q2_answer
        number q3_answer
        number q4_answer
        number q5_answer
        string q6_ranking "JSON"
        number q7_answer
    }
```

**Custom Object Properties:**

| Property | Type | Description |
|----------|------|-------------|
| `assessment_date` | Date | Completion timestamp |
| `category` | Dropdown | C, M, V, R, or S |
| `archetype` | Single-line text | Full archetype name |
| `score_cost` | Number | Cost-driven score (0-17) |
| `score_market` | Number | Market-driven score (0-17) |
| `score_value` | Number | Value-driven score (0-17) |
| `score_reactive` | Number | Reactive score (0-17) |
| `score_systemic` | Number | Systemic score (0-17) |
| `q1_answer` | Number | Question 1 response (0-4) |
| `q2_answer` | Number | Question 2 response (0-4) |
| `q3_answer` | Number | Question 3 response (0-4) |
| `q4_answer` | Number | Question 4 response (0-4) |
| `q5_answer` | Number | Question 5 response (0-4) |
| `q6_ranking` | Multi-line text | Question 6 ranking (JSON) |
| `q7_answer` | Number | Question 7 response (0-4) |

### 3. HubSpot Form

**Form Fields:**

| Field | Type | Visible | Required | Purpose |
|-------|------|---------|----------|---------|
| `email` | Email | ✅ Yes | ✅ Yes | Contact identifier |
| `firstname` | Text | ✅ Yes | ❌ No | Personalization (optional) |
| `temp_data_transport_json` | Hidden | ❌ No | ✅ Yes | Diagnostic data transport |

**Form Configuration:**
- **Spam Protection:** Enable reCAPTCHA
- **Double Opt-in:** Optional (your preference)
- **Redirect:** Back to diagnostic results page
- **Notifications:** Optional email to sales team

---

## HubSpot Configuration

### Step 1: Create Contact Property

**Navigate:** Settings → Properties → Contact Properties → Create Property

**Configuration:**
- **Label:** Temporary Data Transport JSON
- **Internal Name:** `temp_data_transport_json`
- **Field Type:** Multi-line text
- **Description:** "Temporary transport field for passing structured data from forms to workflows. Used for assessments, diagnostics, surveys, and integrations. Automatically cleared after workflow processing."
- **Group:** Contact Information (or create new group: "Integrations")
- **Show in Forms:** Yes
- **Display Width:** Full width

### Step 2: Create Custom Object

**Navigate:** Settings → Data Management → Objects → Create Custom Object

**Configuration:**
- **Name (Singular):** Profit Stream Assessment
- **Name (Plural):** Profit Stream Assessments
- **Description:** Stores results from the Profit Stream Diagnostic survey
- **Primary Property Name:** Assessment ID (auto-generated)
- **Associate With:** Contacts
- **Association Label:** "completed" (e.g., "Contact completed Assessment")

**Add Properties:** (Use table from Components section above)

### Step 3: Create HubSpot Form

**Navigate:** Marketing → Lead Capture → Forms → Create Form

**Form Type:** Embedded form

**Add Fields:**
1. Email (visible, required)
2. First Name (visible, optional)
3. temp_data_transport_json (hidden, required)

**Form Settings:**
- **Form Name:** Profit Stream Diagnostic Submission
- **Language:** English
- **GDPR Options:** Configure per your requirements
- **Notifications:** Optional

**After Form is Created:** Note the Form GUID for React integration

---

## React App Integration

### JSON Data Structure

```javascript
// Structure sent to HubSpot
{
  "type": "profit_stream_diagnostic",
  "version": "1.0",
  "timestamp": "2026-01-08T15:30:00.000Z",
  "category": "C",
  "archetype": "The Cost Guardian",
  "scores": {
    "C": 12,
    "M": 8,
    "V": 6,
    "R": 4,
    "S": 5
  },
  "questions": {
    "q1": 0,
    "q2": 4,
    "q3": 2,
    "q4": 1,
    "q5": 3,
    "q6": "{\"0\":1,\"1\":2,\"2\":3,\"3\":4,\"4\":5}",
    "q7": 2
  }
}
```

### React Submission Code

```javascript
// Add to React app after calculating results

const HUBSPOT_PORTAL_ID = '5911074';
const HUBSPOT_FORM_GUID = 'your-form-guid-here'; // Get from HubSpot

// Get HubSpot cookie for tracking
const getHubSpotCookie = () => {
  const cookies = document.cookie.split(';');
  for (let cookie of cookies) {
    const [name, value] = cookie.trim().split('=');
    if (name === 'hubspotutk') return value;
  }
  return null;
};

// Submit diagnostic data to HubSpot
const submitToHubSpot = async (email, firstName = '') => {
  // Package all diagnostic data as JSON
  const diagnosticData = {
    type: 'profit_stream_diagnostic',
    version: '1.0',
    timestamp: new Date().toISOString(),
    category: result.category,
    archetype: categoryInfo[result.category].archetypeName,
    scores: {
      C: result.scores.C,
      M: result.scores.M,
      V: result.scores.V,
      R: result.scores.R,
      S: result.scores.S
    },
    questions: {
      q1: answers[1],
      q2: answers[2],
      q3: answers[3],
      q4: answers[4],
      q5: answers[5],
      q6: JSON.stringify(answers[6]), // Ranking is already JSON
      q7: answers[7]
    }
  };

  // Submit to HubSpot Forms API
  try {
    const response = await fetch(
      `https://api.hsforms.com/submissions/v3/integration/submit/${HUBSPOT_PORTAL_ID}/${HUBSPOT_FORM_GUID}`,
      {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          fields: [
            {
              name: 'email',
              value: email
            },
            {
              name: 'firstname',
              value: firstName
            },
            {
              name: 'temp_data_transport_json',
              value: JSON.stringify(diagnosticData)
            }
          ],
          context: {
            hutk: getHubSpotCookie(), // HubSpot tracking cookie
            pageUri: window.location.href,
            pageName: 'Profit Stream Diagnostic'
          }
        })
      }
    );

    if (response.ok) {
      console.log('Successfully submitted to HubSpot');
      return true;
    } else {
      console.error('HubSpot submission failed:', await response.text());
      return false;
    }
  } catch (error) {
    console.error('Error submitting to HubSpot:', error);
    // Don't block user from seeing results
    return false;
  }
};

// Modify existing handleEmailSubmit function
const handleEmailSubmit = async () => {
  if (email && email.includes('@')) {
    localStorage.setItem('profitStreamEmail', email);
    setEmailSubmitted(true);

    // Submit to HubSpot
    await submitToHubSpot(email);

    // Proceed to results
    proceedToResults();
  }
};

// Also handle skip scenario
const skipEmail = () => {
  // No HubSpot submission, just show results
  proceedToResults();
};
```

### Integration Points in React App

```javascript
// In ProfitStreamDiagnostic component

// Email capture screen - modify handleEmailSubmit
const handleEmailSubmit = async () => {
  if (email && email.includes('@')) {
    localStorage.setItem('profitStreamEmail', email);
    setEmailSubmitted(true);

    // NEW: Submit to HubSpot before showing results
    await submitToHubSpot(email);

    proceedToResults();
  }
};

// Skip email - no changes needed
const skipEmail = () => {
  proceedToResults(); // No HubSpot submission
};
```

---

## Workflow Design

### Workflow Overview

**Workflow Name:** Profit Stream Diagnostic - Process Submission

**Trigger:** Form submission (Profit Stream Diagnostic Submission)

```mermaid
graph TD
    A[Form Submitted] -->|Trigger| B[Workflow Starts]
    B --> C[Parse JSON Data]
    C --> D[Create Custom Object]
    D --> E[Associate with Contact]
    E --> F[Clear Transport Field]
    F --> G{Send Email?}
    G -->|Yes| H[Send Results Email]
    G -->|No| I[End]
    H --> I

    style A fill:#e1f5ff
    style I fill:#e8f5e9
```

### Workflow Actions

#### Action 1: Create Custom Object Record

**Action Type:** Create record

**Object Type:** Profit Stream Assessment

**Property Mappings:**

Since HubSpot workflows cannot directly parse JSON without custom code actions (Operations Hub Pro), we have two options:

**Option A: Use Workflow Extension/Webhook (Recommended)**

Set up a webhook that receives the contact data, parses JSON, and creates the custom object via API.

**Option B: Use Multiple Transport Fields (Simpler)**

Instead of 1 JSON field, use 5-7 structured fields:

| Contact Property | Purpose |
|-----------------|---------|
| `temp_category` | Category (C/M/V/R/S) |
| `temp_archetype` | Archetype name |
| `temp_scores` | CSV: "12,8,6,4,5" |
| `temp_questions` | CSV: "0,4,2,1,3,{...},2" |

This allows direct workflow mapping without JSON parsing.

### Recommended: Hybrid Approach

**Use both:**
1. `temp_data_transport_json` - Full backup of all data
2. `temp_category` - For workflow filtering/routing
3. `temp_archetype` - For workflow personalization

**Workflow can:**
- Use `temp_category` for immediate conditional logic
- Send `temp_data_transport_json` to webhook for full processing
- Clear all temp fields after processing

---

## Security & Validation

### Form-Level Security

**HubSpot Form Provides:**
- ✅ reCAPTCHA / CAPTCHA options
- ✅ Rate limiting (automatic)
- ✅ Domain validation
- ✅ Spam detection

**Enable in Form Settings:**
```
Settings → Spam Prevention
- Enable reCAPTCHA v3
- Block free email providers (optional)
- Require double opt-in (optional)
```

### Workflow-Level Validation

**Add to Workflow:**

```mermaid
graph TD
    A[Form Submission] --> B{Validation Branch}
    B -->|Valid JSON| C[Process Data]
    B -->|Invalid| D[Send Error Notification]
    C --> E{Category Valid?}
    E -->|Yes| F[Create Custom Object]
    E -->|No| D

    style D fill:#fee
    style F fill:#efe
```

**Validation Steps:**
1. Check `temp_data_transport_json` is not empty
2. Check data contains required fields (category, scores)
3. Check category is in list: C, M, V, R, S
4. If invalid: Send notification to admin, do not process

### Data Validation in React

```javascript
// Before submitting to HubSpot
const validateDiagnosticData = () => {
  if (!result.category || !['C','M','V','R','S'].includes(result.category)) {
    console.error('Invalid category');
    return false;
  }

  if (Object.keys(answers).length < 7) {
    console.error('Incomplete answers');
    return false;
  }

  return true;
};

// In submission function
if (!validateDiagnosticData()) {
  alert('Please complete all questions');
  return;
}
```

---

## Future Extensibility

### Reusable Transport Pattern

The `temp_data_transport_json` field can be reused for future assessments:

```javascript
// Leadership Assessment
{
  type: 'leadership_assessment',
  version: '1.0',
  timestamp: '2026-03-15T10:00:00.000Z',
  // ... assessment-specific data
}

// Customer Satisfaction Survey
{
  type: 'customer_satisfaction_survey',
  version: '1.0',
  timestamp: '2026-06-01T14:30:00.000Z',
  // ... survey-specific data
}

// Onboarding Questionnaire
{
  type: 'onboarding_questionnaire',
  version: '1.0',
  timestamp: '2026-08-10T09:00:00.000Z',
  // ... questionnaire-specific data
}
```

### Workflow Routing by Type

```mermaid
graph TD
    A[Form Submission] --> B[Parse JSON]
    B --> C{Check Type}
    C -->|profit_stream_diagnostic| D[Create Profit Stream Object]
    C -->|leadership_assessment| E[Create Leadership Object]
    C -->|customer_satisfaction| F[Create Survey Object]
    C -->|unknown| G[Log Error]

    D --> H[Clear Transport Field]
    E --> H
    F --> H
```

### Versioning Support

The `version` field in JSON allows for backward compatibility:

```javascript
// Version 1.0 - Current
{
  type: 'profit_stream_diagnostic',
  version: '1.0',
  // ... original fields
}

// Version 2.0 - Future (with additional fields)
{
  type: 'profit_stream_diagnostic',
  version: '2.0',
  // ... original fields
  industry: 'SaaS',
  company_size: '50-200',
  // ... new fields
}
```

Workflow can check version and handle accordingly.

---

## Summary

### Architecture Benefits

| Benefit | Description |
|---------|-------------|
| **Clean Contacts** | Only 1 temporary field, no diagnostic pollution |
| **Scalable Data Model** | Custom objects for structured diagnostic data |
| **Sales-Friendly** | Workflows allow customization and automation |
| **Secure** | HubSpot form spam protection + validation |
| **Reusable** | Pattern works for future assessments/surveys |
| **All HubSpot Native** | No external dependencies (Zapier, etc.) |
| **Cost Effective** | Uses existing HubSpot Pro features |

### Final Architecture Diagram

```mermaid
graph TB
    subgraph "User Experience"
        A[Complete Diagnostic]
        B[Provide Email]
        C[See Results]
    end

    subgraph "HubSpot CMS"
        D[Landing Page<br/>React App Embedded]
    end

    subgraph "Data Capture"
        E[HubSpot Form<br/>3 Fields]
    end

    subgraph "Data Processing"
        F[Contact Record<br/>email + temp field]
        G[Workflow<br/>Parse & Process]
    end

    subgraph "Data Storage"
        H[Custom Object<br/>15 Properties]
        I[Association<br/>Contact ↔ Assessment]
    end

    subgraph "Follow-up"
        J[Email Results]
        K[Sales Notification]
        L[Clear Temp Field]
    end

    A --> B
    B --> D
    D --> E
    E --> F
    F --> G
    G --> H
    G --> I
    G --> J
    G --> K
    G --> L
    J --> C

    style F fill:#ffd
    style H fill:#dff
    style L fill:#dfd
```

---

## Next Steps

1. **Create HubSpot Custom Object** - Define schema for Profit Stream Assessment
2. **Create Contact Property** - Add `temp_data_transport_json` field
3. **Create HubSpot Form** - Set up form with 3 fields
4. **Build Workflow** - Configure automation for data processing
5. **Modify React App** - Add HubSpot form submission
6. **Test Integration** - Verify end-to-end flow
7. **Deploy Landing Page** - Publish to HubSpot CMS

---

**Document Version:** 1.0
**Last Updated:** 2026-01-08
**Architecture Status:** Approved - Ready for Implementation
