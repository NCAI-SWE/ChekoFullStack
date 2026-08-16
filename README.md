<h1 align="center">CHEKO</h1>
<img src="assets/cheko-logo.png" alt="Cheko" width="200" align="right" />

<p align="center"><em>Cheko is a restaurant system that allows users to browse through the menu.</em></p>

 **Cheko** is a restaurant chain. This exercise builds its web app in a **React + Spring Boot project**: the **Home tab** where users search, filter and browse the menu, and the **Map tab** where restaurant locations are pinned on an interactive map. The **Home tab** and **Map tab** are both **required**; dark mode, map search/filter and the bonus backend question are **optional** — take them if you have the time.

| | |
| --- | --- |
| **Deliverable** | A responsive web app with two main tabs (Home and Map) |
| **Frontend** | TypeScript / ReactJS |
| **Backend** | Java / Spring Boot |
| **Database** | Postgres |
| **Runtime** | Docker Compose — `docker compose up` starts everything |
| **Design spec** | [Figma — UI-TASK](https://www.figma.com/file/70fW83Cmgm7gLVQ6FfeoaN/UI-TASK) |
| **Data** | SQL scripts in [`/sql`](./sql) — `menu` table + 50 seed rows |
| **Judged on** | Creativity · attention to detail · strength of approach over completion |
| **Submission** | GitHub <u>private</u> repo shared with appropriate progress |

---

> Please note that the primary objective of this task is to evaluate your **creativity** and **attention to detail** when building such a system. We expect you to demonstrate a **strong approach**, as it is more important to us than the completion of the assignment.

---

### 🎯 Objective

Build the Cheko menu browser in one project that demonstrates your ability to:

- Build a **responsive web app** with two main tabs — **Home** and **Map**.
- Implement **search and filter** honestly over the `menu` data — match on `name` or `description`.
- Compose a **card-driven UI** with counters, popups and per-type summary cards.
- Render an **interactive map** with restaurant markers and tooltips.
- Run the **whole system** — frontend, backend, Postgres — through **Docker Compose**.

---

### 📋 Requirements

#### Home tab

- Build **Search** functionality. For example when a user writes "Soup", show items whose menu `name` or `description` contains the word "soup".
- **Filter** dishes by type (Soup, Rice, others).
- Right below the search and filter bar, there should be **cards displaying the number of items in each type**.
- Display the menu items as **arranged cards**.
- Each menu item (card) should have a **counter**, and the functionality of **increasing and decreasing** the counter.
- On card click, show a **popup with its details**.

#### Map tab

- Display a map, for this use **Mapbox GL JS**.
- Add **markers** as restaurant locations on the map.
- On marker click, display a **tooltip**.
- Optional:
  - Add **search** functionality to map (search markers).
  - Add **filter** functionality to map (filter markers).

---

### 🔧 Technical Requirements

#### Core Technology Stack

| Component | Technology |
| --- | --- |
| Frontend | **TypeScript** / **ReactJS** |
| Backend | **Java** / **Spring Boot** |
| Database | **Postgres** |
| Map | **Mapbox GL JS** |
| Runtime | **Docker Compose** — the whole project runs through it |
| Version control | **GitHub** — repo shared with appropriate progress |

---

### 🎨 Diagram

<p align="center">
  <img src="assets/diagram.png" alt="Cheko" width="600" />
</p>

---

### 🎨 UI Design

Design Figma URL:
https://www.figma.com/file/70fW83Cmgm7gLVQ6FfeoaN/UI-TASK

#### Home page

<img src="assets/home-page.png" alt="Home page" />

#### Breakfast Details

<img src="assets/breakfast-details.png" alt="Breakfast Details" />

#### Restaurant location On map

<img src="assets/restaurant-location-map.png" alt="Restaurant location On map" />

#### Dark mode (optional)

<img src="assets/dark-mode.png" alt="Dark mode (optional)" />

---

### 🗄️ SQL Scripts

The following scripts will be helpful to get menu information. You are free to use any script and dummy data that suits your needs.

| File | Contents |
| --- | --- |
| [`sql/01_schema.sql`](./sql/01_schema.sql) | `CREATE TABLE menu` — schema definition |
| [`sql/02_seed_data.sql`](./sql/02_seed_data.sql) | 50 `INSERT` statements — dummy menu data across all categories |

See [`sql/README.md`](./sql/README.md) for schema details and loading instructions.

---

### 🚫 What Is Optional

These items are **not required** — take them only if the required flows are finished and solid:

- **Dark mode** for the web app.
- **Map search** functionality (search markers).
- **Map filter** functionality (filter markers).

> Adding optional items instead of finishing the required Home and Map tabs counts against you.

---

### ✨ Bonus

- Develop a **backend service** to retrieve the **second-highest calorie meal per category**.

---

### 📝 Submission

1. Push your code to a GitHub private repository, and assign this account as a collaborator. To assign, go to repository's settings > Collaborators > Add people and search for NCAI-SWE.
2. The repo should have **appropriate progress** on GitHub — keep your commit history, we read it.
3. `docker compose up` must start the entire thing: frontend, backend and Postgres — **no external services** beyond the map provider.
4. Provide a project `README.md` documenting your assumptions and decisions: which map library you chose and why, how search/filter is implemented, and any divergence from the suggested data.
5. The Database shall be **Postgres**, the backend **Java with Spring Boot**, the frontend **TypeScript/JavaScript with ReactJS**.

Remember, we value **quality over quantity**. A well-crafted subset of the features with clear documentation of what remains is better than all features at low fidelity.

### Good Luck! 🚀
