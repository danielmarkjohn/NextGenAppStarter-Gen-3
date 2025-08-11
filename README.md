# NextGenApp Gen 3 - Enterprise Next.js Full Stack Boilerplate

The **ultimate** boilerplate for building modern, production-ready web apps with **Next.js**, **GraphQL**, **MongoDB**, and enterprise-grade tooling.

---

## 🚀 Features

- **Frontend:** Next.js + React + TailwindCSS + Apollo Client
- **Backend:** API routes with Apollo Server + MongoDB
- **RBAC Middleware** with sample protected pages & resolvers
- **Swagger UI** served dynamically from `/api/docs`
- **E2E Testing:** Playwright integrated with CI
- **Component Development:** Storybook setup
- **Auth:** JWT login, registration, forgot/reset password (SendGrid-ready)
- **Code Generators:** Components, pages, resolvers, test stubs, index exports
- **Kubernetes:** Helm charts + K8s manifests
- **CI/CD:** AWS EKS deploy pipeline via GitHub Actions
- **Logging:** Advanced Winston-based logger

---

## 📂 Folder Structure

<codeblock>
NextGenApp/
  src/
    components/
    pages/
    server/
      middleware/
      resolvers/
    scripts/
  infra/
    helm/
    k8s/
  tests/
    e2e/
  .github/workflows/
</codeblock>

---

## 🛠️ Setup

**1. Install dependencies**

<codeblock>
npm install
</codeblock>

**2. Setup environment variables**

Create a `.env` file with:

<codeblock>
MONGODB_URI=mongodb+srv://...
JWT_SECRET=changeme
SENDGRID_API_KEY=yourkey
</codeblock>

**3. Run development**

<codeblock>
npm run dev
</codeblock>

**4. View Swagger Docs**

Visit: `http://localhost:3000/api/docs`

---

## 🧪 Run Tests

<codeblock>
npm run test
npm run e2e
</codeblock>

---

## ☁️ Deploy to AWS EKS

The repository includes:

- Helm chart (`infra/helm`)
- GitHub Actions workflow (`.github/workflows/aws-deploy.yml`)

Ensure GitHub secrets are set:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `ECR_REPO`
- `EKS_CLUSTER`

Then push to `main` to trigger CI/CD.

---

## 📜 License

MIT
