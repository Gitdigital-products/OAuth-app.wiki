# 1. Home (The Overview)
The landing page of your Wiki. It should explain what GitDigital is in one sentence and link to the other sections.
 * Content: Project vision, high-level architecture, and "Quick Start" links.
 * Key Phrase: "GitDigital Products: Bridging the gap between high-performance code and digital commerce."
2. Authentication & OAuth Guide
Since we just set up your OAuth app, this page is crucial for anyone trying to contribute or understand how their data is handled.
 * Content: How the redirect_uri works, how to get a local CLIENT_ID, and a security disclaimer about the Client Secret.
 * Visual:
3. Product Integration API
If you plan to let others "list" products or check licenses via code, document it here.
 * Content: Endpoint list (e.g., /api/v1/products), request/response examples in JSON, and rate-limiting info.
4. Contributor Guidelines
How can others help you build GitDigital?
 * Content: Branching strategy (e.g., use feature/ branches), code style (Prettier/ESLint), and how to update the Badge Wall.
🛠 How to Set It Up (The "Git" Way)
Did you know the GitHub Wiki is actually its own hidden Git repository? You can clone it locally to edit it in your favorite code editor.
 * Go to your repo and click the Wiki tab.
 * Click Create the first page.
 * To edit locally, use this command:
   git clone https://github.com/GitDigital-products/gitdigital-products.github.io.wiki.git

📝 A "Pro" Wiki Sidebar
To make your Wiki easy to navigate, create a _Sidebar.md file. It will show up on every page. Use this code:
### 📖 Documentation
- [[Home]]
- [[Authentication-Setup]]
- [[API-Reference]]

### 🤝 Community
- [[Contributing]]
- [[Code-of-Conduct]]

---
**Status:** ![Operational](https://img.shields.io/badge/Status-Live-brightgreen)

