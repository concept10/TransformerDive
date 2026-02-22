# TypeScript Fullstack to Ignition Perspective Converter

This guide details how to convert a TypeScript/React fullstack application — such as this TransformerDive app — into an Ignition Perspective module, including Views, Pages, App navigation, Gateway scripting, and a custom Tag Provider that exposes TypeScript types and variables as Ignition tags.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Concept Mapping: React/TS vs. Perspective](#2-concept-mapping-reactts-vs-perspective)
3. [Project Structure Mapping](#3-project-structure-mapping)
4. [Converting React Components to Perspective Views](#4-converting-react-components-to-perspective-views)
5. [Converting Pages to Perspective Pages and Apps](#5-converting-pages-to-perspective-pages-and-apps)
6. [Converting React Router to Perspective App Navigation](#6-converting-react-router-to-perspective-app-navigation)
7. [Converting Express API Routes to Gateway Scripts](#7-converting-express-api-routes-to-gateway-scripts)
8. [Exposing TypeScript Types as a Custom Tag Provider](#8-exposing-typescript-types-as-a-custom-tag-provider)
9. [Packaging as an Ignition Perspective Module](#9-packaging-as-an-ignition-perspective-module)
10. [Deployment and Testing](#10-deployment-and-testing)
11. [Reference: TransformerDive Conversion Example](#11-reference-transformerdive-conversion-example)

---

## 1. Architecture Overview

### React/TypeScript Fullstack (this application)

```
Browser ──► React SPA (Vite/TypeScript)
               │
               │ HTTP / REST API
               ▼
          Express Server (Node.js/TypeScript)
               │
               ▼
          In-Memory / PostgreSQL Storage
```

### Ignition Perspective

```
Browser / Mobile ──► Perspective Session (WebSocket)
                          │
                          │ Tag reads/writes, Gateway RPC
                          ▼
                    Ignition Gateway (Java)
                          │
                    ┌─────┴──────┐
                    ▼            ▼
               Tag Provider   Module Scripts
               (OPC, DB,      (Python/Jython)
                Custom)
```

Key differences:

| Concern | React/TypeScript | Ignition Perspective |
|---|---|---|
| UI runtime | Browser JavaScript | Browser JavaScript (Perspective client) |
| UI definition | `.tsx` component files | JSON View resources (`.json`) |
| Routing | `wouter` / React Router | Perspective App Pages |
| State | React state / Context | Perspective Session/View props and Tags |
| Backend logic | Express routes (TypeScript) | Gateway scripts (Python/Jython) |
| Data store | REST API / DB | Ignition Tag system + databases |
| Packaging | npm / Vite bundle | Ignition `.modl` file (Java module SDK) |

---

## 2. Concept Mapping: React/TS vs. Perspective

### UI Layer

| React/TypeScript concept | Perspective equivalent |
|---|---|
| `React.FC` component (`*.tsx`) | Perspective **View** (JSON resource) |
| Component props | View **params** (typed, with defaults) |
| Component state (`useState`) | View **custom props** or **session props** |
| `React.Context` | **Session custom properties** |
| CSS / Tailwind class | Perspective **style** object on each component |
| `shadcn/ui` button, card, etc. | Perspective built-in components (Button, Label, etc.) |
| `React.lazy` / `Suspense` | Perspective lazy-loaded embedded views |
| `<img>`, `<video>` | Perspective Image / Video component |

### Routing and Navigation

| React/TypeScript concept | Perspective equivalent |
|---|---|
| `wouter` / React Router `<Route>` | Perspective **Page** (path-mapped) |
| `<Switch>` with multiple routes | Perspective **App** (collection of Pages) |
| `useLocation` / `useHistory` | `system.perspective.navigate()` (scripting) |
| Route params (`/section/:slug`) | Page URL parameters |
| 404 page | Perspective default/fallback Page |

### Data and Backend

| React/TypeScript concept | Perspective equivalent |
|---|---|
| Express `GET /api/content` | Gateway **tag read** or named query |
| Express `POST /api/quiz/submit` | Gateway **message handler** or script |
| Drizzle ORM / PostgreSQL | Ignition **database connections** + named queries |
| `React Query` data cache | Perspective **binding** (tag, query, or expression) |
| `shared/schema.ts` Zod types | Custom **Tag Provider** tag definitions |

---

## 3. Project Structure Mapping

### Current TypeScript structure

```
project-root/
├── client/src/
│   ├── components/        # Reusable UI components
│   ├── contexts/          # React context providers
│   ├── hooks/             # Custom React hooks
│   ├── layouts/           # Page layout components
│   ├── pages/             # Page-level components
│   └── App.tsx            # Root component + router
├── server/
│   ├── index.ts           # Express entry point
│   ├── routes.ts          # REST API routes
│   └── storage.ts         # Data storage layer
└── shared/
    └── schema.ts          # Shared data models (Drizzle + Zod)
```

### Target Ignition module structure

```
ignition-module/
├── module.xml                     # Module descriptor
├── gateway/
│   ├── src/main/java/
│   │   └── com/example/module/
│   │       ├── GatewayHook.java   # Module lifecycle hook
│   │       ├── TagProviderConfig.java
│   │       └── tags/
│   │           ├── SectionTag.java
│   │           ├── QuizTag.java
│   │           └── UserProgressTag.java
│   └── src/main/resources/
│       └── module-gateway-scripts.py  # Gateway Jython scripts
├── perspective/
│   └── src/main/resources/
│       └── mounted/
│           └── res/
│               └── transformerdive/
│                   ├── app/           # App resource
│                   ├── views/
│                   │   ├── Home/
│                   │   │   └── view.json
│                   │   ├── AttentionPlayground/
│                   │   │   └── view.json
│                   │   ├── Login/
│                   │   │   └── view.json
│                   │   └── components/
│                   │       ├── ArchitectureDiagram/
│                   │       │   └── view.json
│                   │       ├── AttentionVisualizer/
│                   │       │   └── view.json
│                   │       ├── CodeBlock/
│                   │       │   └── view.json
│                   │       └── QuizQuestion/
│                   │           └── view.json
│                   └── pages/
│                       ├── home.page.json
│                       ├── playground.page.json
│                       ├── login.page.json
│                       └── not-found.page.json
└── build.gradle                   # Gradle build file
```

---

## 4. Converting React Components to Perspective Views

### How Perspective Views work

Every Perspective View is a JSON file describing a component tree. Each component has:

- `type`: component class name (e.g., `ia.display.label`)
- `position`: layout position/size
- `props`: component-specific properties
- `custom`: custom properties (the equivalent of component state)
- `params`: parameters passed in from a parent view (the equivalent of React props)
- `meta`: metadata (name, tooltip, etc.)

### Step-by-step conversion

#### 1. Identify component props → View params

In TypeScript:

```typescript
interface QuizQuestionProps {
  questionNumber: number;
  question: string;
  options: QuizOption[];
  explanation: string;
}

export default function QuizQuestion({ questionNumber, question, options, explanation }: QuizQuestionProps) {
  // ...
}
```

In Perspective (`view.json` params section):

```json
{
  "params": {
    "questionNumber": {
      "type": "number",
      "value": 0
    },
    "question": {
      "type": "string",
      "value": ""
    },
    "options": {
      "type": "dataset",
      "value": {
        "columns": [
          { "name": "id", "type": "String" },
          { "name": "text", "type": "String" },
          { "name": "isCorrect", "type": "Boolean" }
        ],
        "rows": []
      }
    },
    "explanation": {
      "type": "string",
      "value": ""
    }
  }
}
```

#### 2. Identify component state → View custom properties

In TypeScript:

```typescript
const [selectedOption, setSelectedOption] = useState<string | null>(null);
const [isAnswered, setIsAnswered] = useState(false);
```

In Perspective (`view.json` custom section):

```json
{
  "custom": {
    "selectedOption": null,
    "isAnswered": false
  }
}
```

#### 3. Convert JSX layout → Perspective component tree

In TypeScript (simplified):

```tsx
return (
  <div className="quiz-card">
    <h3>Question {questionNumber}</h3>
    <p>{question}</p>
    <ul>
      {options.map(opt => (
        <button key={opt.id} onClick={() => handleSelect(opt.id)}>
          {opt.text}
        </button>
      ))}
    </ul>
    {isAnswered && <p className="explanation">{explanation}</p>}
  </div>
);
```

In Perspective (`view.json` root component):

```json
{
  "type": "ia.container.flex",
  "position": { "basis": "auto" },
  "props": {
    "direction": "column",
    "style": {
      "classes": "quiz-card"
    }
  },
  "children": [
    {
      "type": "ia.display.label",
      "meta": { "name": "QuestionTitle" },
      "props": {
        "text": {
          "binding": {
            "type": "expr",
            "config": {
              "expression": "\"Question \" + {view.params.questionNumber}"
            }
          }
        },
        "style": { "fontSize": "1.2rem", "fontWeight": "bold" }
      }
    },
    {
      "type": "ia.display.label",
      "meta": { "name": "QuestionText" },
      "props": {
        "text": {
          "binding": {
            "type": "param",
            "config": { "paramPath": "question" }
          }
        }
      }
    },
    {
      "type": "ia.container.flex",
      "meta": { "name": "OptionsContainer" },
      "props": { "direction": "column" },
      "children": [
        {
          "type": "ia.input.button",
          "meta": { "name": "OptionButton" },
          "props": {
            "text": "Option text (use Perspective Flex Repeater for dynamic lists)",
            "action": {
              "binding": {
                "type": "expr",
                "config": { "expression": "{view.custom.isAnswered}" }
              }
            }
          }
        }
      ]
    }
  ]
}
```

> **Note on dynamic lists**: For `Array.map()` patterns in React, use the Perspective **Flex Repeater** component. It iterates over a dataset or array and stamps out child view instances for each row.

#### 4. Convert event handlers → component script actions

In TypeScript:

```typescript
const handleSelect = (optionId: string) => {
  setSelectedOption(optionId);
  setIsAnswered(true);
};
```

In Perspective (component `events` → `onActionPerformed`):

```json
{
  "type": "ia.input.button",
  "meta": { "name": "OptionButton" },
  "events": {
    "component": {
      "onActionPerformed": {
        "action": "script",
        "script": "self.view.custom.selectedOption = event.source.props.text\nself.view.custom.isAnswered = True"
      }
    }
  }
}
```

---

## 5. Converting Pages to Perspective Pages and Apps

### Perspective App structure

A Perspective **App** is a top-level resource containing:

- **Pages**: URL-addressable units, each wrapping a View
- **Dock items**: persistent UI elements (sidebars, navbars)
- **Startup props**: default session props

### Mapping routes to Pages

The TransformerDive router:

```typescript
<Route path="/" component={Home} />
<Route path="/playground" component={AttentionPlayground} />
<Route path="/dashboard" component={UserDashboard} />
<Route path="/search" component={Search} />
<Route path="/api-docs" component={ApiDocs} />
<Route path="/login" component={Login} />
<Route component={NotFound} />
```

Maps to `app.json`:

```json
{
  "name": "TransformerDive",
  "pages": [
    {
      "name": "Home",
      "url": "/",
      "view": "transformerdive/views/Home"
    },
    {
      "name": "AttentionPlayground",
      "url": "/playground",
      "view": "transformerdive/views/AttentionPlayground"
    },
    {
      "name": "Dashboard",
      "url": "/dashboard",
      "view": "transformerdive/views/UserDashboard",
      "requiresAuth": true
    },
    {
      "name": "Search",
      "url": "/search",
      "view": "transformerdive/views/Search"
    },
    {
      "name": "ApiDocs",
      "url": "/api-docs",
      "view": "transformerdive/views/ApiDocs"
    },
    {
      "name": "Login",
      "url": "/login",
      "view": "transformerdive/views/Login"
    },
    {
      "name": "NotFound",
      "url": "/404",
      "view": "transformerdive/views/NotFound",
      "default": true
    }
  ],
  "docks": [
    {
      "name": "Sidebar",
      "position": "left",
      "view": "transformerdive/views/components/Sidebar"
    }
  ]
}
```

### Protected routes (authentication)

The TypeScript `ProtectedRoute` component:

```typescript
function ProtectedRoute({ component: Component }: { component: React.ComponentType }) {
  const { isAuthenticated, isLoading } = useAuth();
  const [, setLocation] = useLocation();

  useEffect(() => {
    if (!isLoading && !isAuthenticated) {
      setLocation("/login");
    }
  }, [isAuthenticated, isLoading, setLocation]);

  return isAuthenticated ? <Component /> : null;
}
```

In Perspective, handle via a **page startup script** in the protected view's `onStartup` event:

```python
# View onStartup event script (Jython)
isAuthenticated = system.perspective.getSessionInfo().get("isAuthenticated", False)
if not isAuthenticated:
    system.perspective.navigate(page="/login")
```

Or use Ignition's built-in **IdP / security zones** configured on the Gateway for role-based access.

---

## 6. Converting React Router to Perspective App Navigation

### Programmatic navigation

TypeScript (`wouter`):

```typescript
const [, setLocation] = useLocation();
setLocation("/playground");
```

Perspective (component script / Gateway script):

```python
system.perspective.navigate(page="/playground")
```

### Passing URL parameters

TypeScript:

```typescript
setLocation(`/section/${slug}`);
// ...
const { slug } = useParams();
```

Perspective:

```python
# Navigate with URL params
system.perspective.navigate(page="/section", params={"slug": slug})
```

```json
// Receive in view.json params
{
  "params": {
    "slug": {
      "type": "string",
      "value": ""
    }
  }
}
```

Access in bindings:

```
{view.params.slug}
```

### Sidebar / navigation component

The `MainLayout` sidebar uses scroll-spy context to highlight the active section. Convert to a Perspective **embedded view** used as a dock item, with active page tracking via a session custom property:

```python
# Set active page in session
system.perspective.setSessionProp("activePage", page)
```

Bind sidebar button styles conditionally:

```json
{
  "props": {
    "style": {
      "classes": {
        "binding": {
          "type": "expr",
          "config": {
            "expression": "if({session.custom.activePage} == '/playground', 'nav-active', 'nav-item')"
          }
        }
      }
    }
  }
}
```

---

## 7. Converting Express API Routes to Gateway Scripts

Ignition replaces the Express server with:

- **Named queries**: for database SELECT/INSERT/UPDATE/DELETE
- **Gateway message handlers**: for RPC-style calls from the client
- **Tag reads/writes**: for real-time data exchange

### Content endpoints

TypeScript (`server/routes.ts`):

```typescript
app.get("/api/content", (req, res) => {
  res.json(storage.getContent());
});

app.get("/api/content/section/:slug", async (req, res) => {
  const section = await storage.getSection(slug);
  res.status(200).json(section);
});
```

Perspective replacement — **Named query** (`getSectionBySlug`):

```sql
SELECT id, title, slug, content, "order"
FROM sections
WHERE slug = :slug
```

Bind to a view using a **Named Query binding**:

```json
{
  "binding": {
    "type": "query",
    "config": {
      "query": "getSectionBySlug",
      "params": {
        "slug": "{view.params.slug}"
      },
      "polling": { "mode": "off" }
    }
  }
}
```

### Quiz submission endpoint

TypeScript:

```typescript
app.post("/api/quiz/submit", isAuthenticated, (req, res) => {
  const { answers } = req.body;
  // ... process answers
  res.status(200).json(results);
});
```

Perspective replacement — **Gateway message handler** (`submitQuiz`):

```python
# Gateway scripting (Jython) — message handler
def handleMessage(payload, origin, user):
    answers = payload.get("answers", [])
    userId = user.getUsername()

    # Validate and score answers
    correct = 0
    results = []
    for answer in answers:
        questionId = answer.get("questionId")
        selected = answer.get("selectedOptionId")
        # Query DB for correct answer
        row = system.db.runScalarQuery(
            "SELECT correct_answer FROM quiz_questions WHERE id = ?",
            [questionId]
        )
        isCorrect = (row == selected)
        if isCorrect:
            correct += 1
        results.append({
            "questionId": questionId,
            "selectedOptionId": selected,
            "isCorrect": isCorrect
        })

    # Persist score
    system.db.runPrepUpdate(
        "INSERT INTO user_quiz_scores (user_id, score, total) VALUES (?, ?, ?)",
        [userId, correct, len(answers)]
    )

    return {"score": correct, "totalQuestions": len(answers), "results": results}
```

Call from Perspective component script:

```python
# Component script (onActionPerformed)
answers = [{"questionId": row["id"], "selectedOptionId": row["selected"]} for row in self.view.custom.answers]
result = system.perspective.sendMessage("submitQuiz", {"answers": answers}, scope="G")
self.view.custom.quizResult = result
```

### Authentication endpoints

Replace the Express auth routes with Ignition's built-in security:

| Express endpoint | Ignition equivalent |
|---|---|
| `POST /api/auth/register` | Ignition user source management API / custom script |
| `POST /api/auth/login` | Perspective built-in session authentication |
| `POST /api/auth/logout` | `system.perspective.logout()` |
| `GET /api/auth/me` | `system.perspective.getSessionInfo()` |

Configure an **Identity Provider (IdP)** on the Ignition Gateway under `Config > Security > Identity Providers`. Use the built-in database user source or integrate with Active Directory / LDAP.

---

## 8. Exposing TypeScript Types as a Custom Tag Provider

### Why a custom Tag Provider?

The `shared/schema.ts` file defines the core data models (`User`, `Section`, `QuizQuestion`, `UserProgress`). Exposing these as tags lets:

- SCADA operators monitor educational content metrics in real time
- External OPC clients subscribe to section completion stats
- Ignition Alarming and historian record quiz performance over time

### Tag tree design

The tag tree mirrors the TypeScript data model:

```
[TransformerDive]
├── Users/
│   └── {username}/
│       ├── id           (Int4)
│       ├── username     (String)
│       └── email        (String)
├── Sections/
│   └── {slug}/
│       ├── id           (Int4)
│       ├── title        (String)
│       ├── order        (Int4)
│       └── content      (String)
├── QuizQuestions/
│   └── {id}/
│       ├── id           (Int4)
│       ├── question     (String)
│       ├── options      (Document/JSON)
│       └── correctAnswer (String)
└── UserProgress/
    └── {userId}/
        ├── progress       (Int4)
        ├── completedSections (Document/JSON)
        ├── quizScores     (Document/JSON)
        └── lastAccessed   (DateTime)
```

### Java implementation

#### `GatewayHook.java`

```java
package com.example.transformerdive;

import com.inductiveautomation.ignition.gateway.model.GatewayContext;
import com.inductiveautomation.ignition.gateway.tags.managed.ManagedTagProvider;
import com.inductiveautomation.ignition.gateway.tags.managed.ProviderConfiguration;

public class GatewayHook extends AbstractGatewayModuleHook {

    private GatewayContext context;
    private ManagedTagProvider tagProvider;
    private TransformerDiveTagManager tagManager;

    @Override
    public void setup(GatewayContext context) {
        this.context = context;
    }

    @Override
    public void startup(LicenseState activationState) {
        // Register the custom tag provider
        ProviderConfiguration config = new ProviderConfiguration("TransformerDive");
        config.setAllowTagCustomization(true);
        tagProvider = context.getTagManager()
            .getOrCreateManagedProvider(config);

        // Start the tag manager that maps schema types to tags
        tagManager = new TransformerDiveTagManager(context, tagProvider);
        tagManager.start();
    }

    @Override
    public void shutdown() {
        if (tagManager != null) {
            tagManager.stop();
        }
        if (tagProvider != null) {
            tagProvider.shutdown();
        }
    }
}
```

#### `TransformerDiveTagManager.java`

Maps TypeScript schema types to tag paths and values:

```java
package com.example.transformerdive;

import com.inductiveautomation.ignition.gateway.tags.managed.ManagedTagProvider;
import com.inductiveautomation.ignition.gateway.tags.managed.WriteHandler;
import com.inductiveautomation.ignition.common.tags.config.types.TagObjectType;
import com.inductiveautomation.ignition.common.tags.model.TagPath;
import com.inductiveautomation.ignition.common.TypeUtilities;

import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;

public class TransformerDiveTagManager {

    private final GatewayContext context;
    private final ManagedTagProvider provider;
    private final ScheduledExecutorService scheduler;

    // Tag paths — mirror of shared/schema.ts types
    private static final String TAG_SECTIONS  = "Sections";
    private static final String TAG_QUIZ      = "QuizQuestions";
    private static final String TAG_PROGRESS  = "UserProgress";

    public TransformerDiveTagManager(GatewayContext context, ManagedTagProvider provider) {
        this.context = context;
        this.provider = provider;
        this.scheduler = Executors.newSingleThreadScheduledExecutor();
    }

    public void start() {
        // Poll the database and update tags every 5 seconds
        scheduler.scheduleAtFixedRate(this::updateTags, 0, 5, TimeUnit.SECONDS);
    }

    public void stop() {
        scheduler.shutdownNow();
    }

    private void updateTags() {
        try {
            updateSectionTags();
            updateUserProgressTags();
        } catch (Exception e) {
            // Log error
        }
    }

    /**
     * Reflects shared/schema.ts `Section` type:
     *   id, title, slug, order, content
     */
    private void updateSectionTags() throws Exception {
        Dataset sections = context.getDatasourceManager()
            .getDatasource("TransformerDive_DB")
            .getConnection()
            .runQuery("SELECT id, title, slug, \"order\", content FROM sections");

        for (int row = 0; row < sections.getRowCount(); row++) {
            String slug = (String) sections.getValueAt(row, "slug");
            String basePath = TAG_SECTIONS + "/" + slug;

            provider.updateValue(basePath + "/id",
                sections.getValueAt(row, "id"), QualityCode.Good);
            provider.updateValue(basePath + "/title",
                sections.getValueAt(row, "title"), QualityCode.Good);
            provider.updateValue(basePath + "/order",
                sections.getValueAt(row, "order"), QualityCode.Good);
            provider.updateValue(basePath + "/content",
                sections.getValueAt(row, "content"), QualityCode.Good);
        }
    }

    /**
     * Reflects shared/schema.ts `UserProgress` type:
     *   userId, progress, completedSections, quizScores, lastAccessed
     */
    private void updateUserProgressTags() throws Exception {
        Dataset progress = context.getDatasourceManager()
            .getDatasource("TransformerDive_DB")
            .getConnection()
            .runQuery(
                "SELECT up.id, u.username, up.progress, " +
                "up.completed_sections, up.quiz_scores, up.last_accessed " +
                "FROM user_progress up JOIN users u ON up.user_id = u.id"
            );

        for (int row = 0; row < progress.getRowCount(); row++) {
            String username = (String) progress.getValueAt(row, "username");
            String basePath = TAG_PROGRESS + "/" + username;

            provider.updateValue(basePath + "/progress",
                progress.getValueAt(row, "progress"), QualityCode.Good);
            provider.updateValue(basePath + "/completedSections",
                progress.getValueAt(row, "completed_sections"), QualityCode.Good);
            provider.updateValue(basePath + "/quizScores",
                progress.getValueAt(row, "quiz_scores"), QualityCode.Good);
            provider.updateValue(basePath + "/lastAccessed",
                progress.getValueAt(row, "last_accessed"), QualityCode.Good);
        }
    }
}
```

### Generating tag provider boilerplate from TypeScript types

Use a build-time code generator to automate the mapping. Given `shared/schema.ts`:

```typescript
export type Section = {
  id: number;
  title: string;
  slug: string;
  order: number;
  content: string;
};
```

A generator script (`scripts/generate-tag-provider.ts`) reads the Drizzle/Zod schema and outputs:

1. The Java tag path constants
2. The `updateValue()` calls for each field
3. The `view.json` param type declarations (for Perspective bindings)

```typescript
// scripts/generate-tag-provider.ts
import { sections, userProgress, quizQuestions } from "../shared/schema";

function drizzleTypeToIgnitionType(colType: string): string {
  const map: Record<string, string> = {
    serial:  "Int4",
    integer: "Int4",
    text:    "String",
    boolean: "Boolean",
    jsonb:   "Document",
  };
  return map[colType] ?? "String";
}

// Generate tag path constants and updateValue calls for each table
function generateTagManagerCode(table: any, tagRoot: string): string {
  const cols = Object.entries(table);
  const lines = cols.map(([col, def]: [string, any]) => {
    const igType = drizzleTypeToIgnitionType(def.dataType);
    return `provider.updateValue("${tagRoot}/" + key + "/${col}", row.${col}, QualityCode.Good); // ${igType}`;
  });
  return lines.join("\n");
}

console.log(generateTagManagerCode(sections, "Sections"));
console.log(generateTagManagerCode(userProgress, "UserProgress"));
```

---

## 9. Packaging as an Ignition Perspective Module

### Prerequisites

- Ignition SDK: [Inductive Automation Module SDK](https://github.com/inductiveautomation/ignition-module-tools)
- Java 11+
- Gradle 7+
- An Ignition Gateway (8.1+) for testing

### Module descriptor (`module.xml`)

```xml
<modules>
  <module>
    <id>com.example.transformerdive</id>
    <name>TransformerDive Perspective Module</name>
    <version>1.0.0</version>
    <requiredIgnitionVersion>8.1.0</requiredIgnitionVersion>
    <requiredFrameworkVersion>8</requiredFrameworkVersion>
    <freeModule>true</freeModule>
    <jar name="transformerdive-gateway.jar" scope="G"/>
    <jar name="transformerdive-designer.jar" scope="CD"/>
    <jar name="transformerdive-client.jar" scope="GCD"/>
    <hook scope="G">com.example.transformerdive.GatewayHook</hook>
    <hook scope="D">com.example.transformerdive.DesignerHook</hook>
  </module>
</modules>
```

### Build file (`build.gradle`)

```groovy
plugins {
    id 'java'
    id 'com.inductiveautomation.ignitionsdk' version '3.1.1'
}

group = 'com.example'
version = '1.0.0'

ignitionModule {
    name     = "TransformerDive"
    moduleId = "com.example.transformerdive"
    moduleVersion = version

    // Reference Perspective resources
    projectScopes = [
        ":gateway"  : "G",
        ":designer" : "D",
        ":common"   : "GCD",
    ]
}

subprojects {
    apply plugin: 'java'
    repositories { mavenCentral() }
    dependencies {
        compileOnly "com.inductiveautomation.ignitionsdk:ignition-common:${sdkVersion}"
        compileOnly "com.inductiveautomation.ignitionsdk:gateway-api:${sdkVersion}"
        compileOnly "com.inductiveautomation.ignitionsdk:perspective-gateway:${sdkVersion}"
    }
}
```

### Perspective resource bundling

Perspective Views and App resources are bundled as **mounted resources** inside the module JAR. Place your JSON view files under:

```
perspective/src/main/resources/mounted/res/transformerdive/
```

The Ignition Gateway automatically serves these at:

```
/res/transformerdive/views/Home/view.json
```

Reference them in the App descriptor by their resource path:

```
transformerdive/views/Home
```

### Build steps

```bash
# 1. Build the React/Vite bundle for any static assets
npm run build

# 2. Copy static assets into the module's mounted resources
cp -r dist/assets perspective/src/main/resources/mounted/res/transformerdive/assets/

# 3. Build the module .modl file
./gradlew buildModule

# Output: build/transformerdive-1.0.0.modl
```

---

## 10. Deployment and Testing

### Install the module on an Ignition Gateway

1. Open the Ignition Gateway web interface: `http://localhost:8088`
2. Navigate to **Config > Modules**
3. Click **Install or Upgrade a Module**
4. Upload `build/transformerdive-1.0.0.modl`
5. Accept the module certificate (or sign with your own)
6. The module installs and restarts relevant services

### Configure the database connection

1. Gateway → **Config > Databases > Connections**
2. Add a new connection named `TransformerDive_DB`
3. Point it at the PostgreSQL database used by the TypeScript app

### Verify the Tag Provider

1. Open **Ignition Designer**
2. Browse the Tag Browser: you should see `[TransformerDive]` at the root
3. Expand to verify `Sections/`, `UserProgress/`, `QuizQuestions/` branches
4. Confirm tags update in real time as data changes

### Open the Perspective App

1. In **Ignition Designer**, open **Project > Perspective > Apps**
2. Confirm the `TransformerDive` App is present with all pages
3. Launch a **Preview Session** from the Designer
4. Navigate to each page and verify:
   - Views render with correct data bindings
   - Navigation between pages works
   - Protected pages redirect to Login when unauthenticated
   - Quiz submission fires the message handler

### Automated tests

Use the Ignition test framework to write integration tests:

```python
# test_tag_provider.py (Gateway Jython tests)
def testSectionTagsExist():
    tags = system.tag.browseTags("[TransformerDive]Sections")
    assert len(tags) > 0, "Expected at least one Section tag"

def testUserProgressUpdates():
    progress = system.tag.readBlocking(["[TransformerDive]UserProgress/admin/progress"])[0]
    assert progress.quality.isGood(), "UserProgress tag quality should be Good"
```

---

## 11. Reference: TransformerDive Conversion Example

This section maps each concrete file in this repository to its Perspective equivalent.

### Component conversions

| TypeScript file | Perspective View path |
|---|---|
| `client/src/pages/Home.tsx` | `transformerdive/views/Home` |
| `client/src/pages/AttentionPlayground.tsx` | `transformerdive/views/AttentionPlayground` |
| `client/src/pages/Login.tsx` | `transformerdive/views/Login` |
| `client/src/pages/UserDashboard.tsx` | `transformerdive/views/UserDashboard` |
| `client/src/pages/Search.tsx` | `transformerdive/views/Search` |
| `client/src/pages/ApiDocs.tsx` | `transformerdive/views/ApiDocs` |
| `client/src/pages/not-found.tsx` | `transformerdive/views/NotFound` |
| `client/src/layouts/MainLayout.tsx` | `transformerdive/views/components/MainLayout` (dock item) |
| `client/src/components/ArchitectureDiagram.tsx` | `transformerdive/views/components/ArchitectureDiagram` |
| `client/src/components/AttentionVisualizer.tsx` | `transformerdive/views/components/AttentionVisualizer` |
| `client/src/components/CodeBlock.tsx` | `transformerdive/views/components/CodeBlock` |
| `client/src/components/QuizQuestion.tsx` | `transformerdive/views/components/QuizQuestion` |
| `client/src/contexts/ScrollSpyContext.tsx` | Session custom property `activePage` |
| `client/src/contexts/AuthContext.tsx` | Perspective session / Gateway IdP |

### Backend conversions

| TypeScript file / route | Ignition equivalent |
|---|---|
| `server/routes.ts` `GET /api/content` | Named query `getSections` |
| `server/routes.ts` `GET /api/content/section/:slug` | Named query `getSectionBySlug` with `:slug` param |
| `server/routes.ts` `GET /api/quiz` | Named query `getQuizQuestions` |
| `server/routes.ts` `POST /api/quiz/submit` | Gateway message handler `submitQuiz` |
| `server/routes.ts` `POST /api/auth/register` | Gateway script `registerUser` |
| `server/routes.ts` `POST /api/auth/login` | Perspective IdP / `system.user.addUser` |
| `server/routes.ts` `POST /api/auth/logout` | `system.perspective.logout()` |
| `server/routes.ts` `GET /api/user/progress` | Named query `getUserProgress` |
| `server/routes.ts` `PATCH /api/user/progress` | Named query + Gateway script `updateUserProgress` |
| `server/storage.ts` | Database connection `TransformerDive_DB` |
| `shared/schema.ts` types | Custom Tag Provider (`[TransformerDive]`) |

### React state / context conversions

| TypeScript pattern | Perspective equivalent |
|---|---|
| `useState(false)` | `view.custom.myBoolProp = false` |
| `useContext(AuthContext)` | `session.props.auth.*` |
| `useContext(ScrollSpyContext)` | `session.custom.activePage` |
| `useQuery(...)` (React Query) | Named Query binding on view prop |
| `useMutation(...)` | Component script calling message handler |
| `localStorage` | `system.perspective.setSessionProp()` |

---

## Additional Resources

- [Inductive Automation Module SDK](https://github.com/inductiveautomation/ignition-module-tools)
- [Ignition Perspective Developer Guide](https://docs.inductiveautomation.com/display/DOC81/Perspective+Module)
- [Ignition Tag System Overview](https://docs.inductiveautomation.com/display/DOC81/Tags)
- [Perspective Scripting Functions](https://docs.inductiveautomation.com/display/DOC81/system.perspective)
- [Ignition Named Queries](https://docs.inductiveautomation.com/display/DOC81/Named+Query)
- [Building Ignition Modules (SDK docs)](https://docs.inductiveautomation.com/display/SE/Building+the+Module)
