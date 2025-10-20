# 🧭 Intent–Actor Driven Pattern (IADP)

### *A Domain-Driven Test Automation Design Pattern for Playwright and Beyond*

---

## 🌟 Overview

The **Intent–Actor Driven Pattern (IADP)** is a **domain-centric test automation architecture** that models real-world **users (Actors)** and their **business goals (Intents)** rather than focusing purely on UI interactions.

It bridges the gap between **technical automation** and **business process modeling**, creating readable, maintainable, and semantically rich test scripts.

---

## 🎯 Motivation

Traditional patterns like **Page Object Model (POM)** and **Screenplay** focus primarily on **technical actions** — clicking, typing, and validating elements.

However, enterprise systems (like healthcare, banking, or insurance) have **multiple user roles** and **complex workflows**, such as:
- A **Nurse** creating a case  
- A **Doctor** assessing the case  
- A **Pathologist** generating a report  

In these cases, tests should express **intent and purpose**, not just steps.  
That’s where **IADP** shines.

---

## 🧱 Core Building Blocks

### 1. **Actor**
Represents a real-world system user (e.g., Doctor, Nurse, Pathologist).  
Each actor:
- Has a unique identity, role, and permissions  
- Can perform multiple **intents**

```ts
class Actor {
  constructor(public name: string, public role: string, public page: Page) {}

  async attemptsTo(intent: Intent) {
    console.log(`${this.role} performing intent: ${intent.description}`);
    await intent.performAs(this);
  }
}
```

---

### 2. **Intent**
Represents *what* an actor wants to achieve (a business goal).  
Internally, each intent uses reusable **Actions** and **Pages**.

```ts
abstract class Intent {
  constructor(public description: string) {}
  abstract performAs(actor: Actor): Promise<void>;
}
```

Example:
```ts
class CreateCaseIntent extends Intent {
  constructor() { super("Create new patient case"); }

  async performAs(actor: Actor) {
    const dashboard = new NurseDashboardPage(actor.page);
    await dashboard.navigate();
    await dashboard.createNewCase({ patient: "John Doe", age: 42 });
  }
}
```

---

### 3. **Page / Actions**
The **Page layer** encapsulates the UI — locators and atomic actions.  
It can be implemented as a **Page Object** or split into **Locators** and **Actions** for more modularity.

```ts
class NurseDashboardPage {
  constructor(private page: Page) {}

  async navigate() { await this.page.goto('/nurse/dashboard'); }
  async createNewCase(details) {
    await this.page.locator('#create-case').click();
    await this.page.fill('#patient-name', details.patient);
    await this.page.fill('#age', details.age.toString());
    await this.page.click('button#submit');
  }
}
```

---

### 4. **Verification**
Instead of validating raw UI state, IADP validates **intent outcomes** —  
i.e., whether a **goal was achieved** from a specific actor’s perspective.

```ts
class Verify {
  static intentCompleted(description: string) {
    return {
      async by(actor: Actor) {
        const dashboard = new DoctorDashboardPage(actor.page);
        await dashboard.expectCaseVisible("John Doe");
      }
    };
  }
}
```

---

## 🧩 Example Test Flow

```ts
test('Nurse creates case, Doctor assesses, Pathologist reports', async ({ page }) => {
  const nurse = new Actor("Alice", "Nurse", page);
  const doctor = new Actor("Bob", "Doctor", page);
  const pathologist = new Actor("Carol", "Pathologist", page);

  // Nurse creates a case
  await nurse.attemptsTo(new CreateCaseIntent());

  // Doctor assesses it
  await doctor.attemptsTo(new AssessCaseIntent());

  // Pathologist creates a report
  await pathologist.attemptsTo(new CreateReportIntent());

  // Verification
  await Verify.intentCompleted("Create new patient case").by(doctor);
});
```

✅ **Readable like a business scenario**, not just automation steps.

---

## 🏗️ Folder Structure

```
/core/
  Actor.ts
  Intent.ts
  Verify.ts

/intents/
  CreateCaseIntent.ts
  AssessCaseIntent.ts
  CreateReportIntent.ts

/pages/
  NurseDashboardPage.ts
  DoctorDashboardPage.ts
  PathologistDashboardPage.ts

/tests/
  EndToEnd.spec.ts
```

---

## 🧠 Key Benefits

| Benefit | Description |
|----------|--------------|
| **Domain Alignment** | Tests mirror real business roles and goals |
| **Scalability** | Add new actors and intents without changing old ones |
| **Reusability** | Shared Page/Action layer |
| **Readability** | Test scripts express human-understandable intent |
| **Multi-role Simulation** | Multiple users in one end-to-end test flow |
| **BDD Integration** | Can naturally integrate with Gherkin / Cucumber |
| **Self-healing Extension** | Easily combine with AI or heuristic locator healing |

---

## 🔄 Relation to Other Patterns

| Pattern | Similarities | Differences |
|----------|--------------|-------------|
| **Screenplay** | Uses `Actor` and `Task` | IADP introduces **domain-specific Intents**, not generic tasks |
| **Page Object Model (POM)** | Both use Page classes | IADP sits *above* POM; focuses on user workflows |
| **Domain-Driven Design (DDD)** | Models business domains | IADP applies DDD thinking to test automation |
| **BDD (Cucumber)** | Both aim for readability | IADP achieves readability in **code**, not just feature files |

---

## 🚀 Potential Extensions

- 🧠 **Intelligent Actors:** AI-powered retry, healing, and decision-making  
- 📊 **Intent-based Analytics:** Metrics on how often intents succeed or fail  
- ⚡ **Role Switching:** Contextual state sharing between actors  
- 🧩 **Data Context Layer:** For storing case IDs, patient data, etc.  
- 🔐 **RBAC Testing:** Validate permissions by restricting actor intents  

---

## 🏁 Summary

The **Intent–Actor Driven Pattern** is:
- Domain-specific  
- Role-aware  
- Readable and maintainable  
- Built for real-world enterprise systems  

It combines the modularity of **Screenplay** with the semantics of **Domain-Driven Design**, making automation code express real human workflows.

---

## 🧩 Suggested Use Cases

- Healthcare systems (Doctor, Nurse, Pathologist workflows)  
- Banking systems (Customer, Teller, Auditor workflows)  
- Insurance claim platforms (Agent, Reviewer, Approver flows)  
- Education systems (Student, Teacher, Admin roles)

---
“This framework is currently in conceptual phase. Code implementation will be added incrementally.”
---

---

## 📘 License

This design pattern is open for community adoption and improvement.  
You are encouraged to reference, adapt, and extend it under the **MIT License**.

---

**Created by:** *Pranesh Gaikwad*  
**Pattern Name:** **Intent–Actor Driven Pattern (IADP)**  
**Framework Example:** *Playwright TypeScript*  
**Version:** 1.0.0  
**© 2025*
