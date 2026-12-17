## Step 1: Introduction to AI Actions

In this exercise, you'll learn to integrate AI capabilities directly into your GitHub Actions workflows using GitHub Copilot CLI. Let's start with understanding the key concepts and then create your first AI-powered workflow!

### 📖 Theory: GitHub Copilot in Actions

#### 🤖 What is GitHub Copilot CLI?

GitHub Models was retired on July 30, 2026. For AI-powered workflows, the official [actions/ai-inference](https://github.com/actions/ai-inference) action now uses the GitHub Copilot CLI.

#### ⚙️ How GitHub Actions work with Copilot CLI

The action runs Copilot CLI on the runner. To authenticate it:

- 🔑 Create a personal access token that can access GitHub Copilot.
- 🔐 Save it as an Actions repository secret named `COPILOT_PAT`.
- 🎯 Pass the secret to the action as `COPILOT_GITHUB_TOKEN`.

> [!TIP]
> Add the secret under **Settings → Secrets and variables → Actions → New repository secret** before running the workflow.

### ⌨️ Activity: Create Your First AI Workflow

Now that you understand the concepts, let's put them into practice! Open a new tab of this repository to follow these steps.

Let's create a simple workflow that we can trigger manually from the GitHub UI.

1. Navigate to the `Code` tab of your repository. Then into `.github/workflows/` directory.

1. Click `Add File` and create a new workflow file named

   ```text
   ask-ai.yml
   ```

1. First, add the workflow name and manual trigger:

   ```yaml
   name: Ask AI
   on:
     workflow_dispatch:
   ```

   > ❗ **Caution:** Copy the contents as provided, as this exact workflow name (`Ask AI`) is required to progress to next steps of this exercise.

1. Now we'll add a job that uses the AI inference action.

   In this simple scenario, we'll ask the AI a simple hardcoded question and display the response in the workflow summary:

   ```yaml
   permissions: {}

   jobs:
     ask-ai:
       runs-on: ubuntu-latest

       steps:
         - name: Set up Node.js
           uses: actions/setup-node@v6
           with:
             node-version: 24

         - name: Install GitHub Copilot CLI
           run: npm install --global @github/copilot

         - name: AI Inference
           id: ai-response
           uses: actions/ai-inference@v3
           with:
             prompt: |
               Give me a programming joke.
             model: gpt-4.1
             provider: copilot
           env:
             COPILOT_GITHUB_TOKEN: {% raw %}${{ secrets.COPILOT_PAT }}{% endraw %}

         - name: Display AI Response
           run: |
             printf '## 🤖 AI Response\n\n%s\n' "$AI_RESPONSE" >> "$GITHUB_STEP_SUMMARY"
           env:
             AI_RESPONSE: {% raw %}${{ steps.ai-response.outputs.response }}{% endraw %}
   ```

   > ❗ **Caution:** Be mindful of YAML formatting! GitHub's file editor will show red underlines for certain YAML errors.

1. Commit the workflow file directly to the `main` branch.

### ⌨️ Activity: Test Your AI Workflow

Now let's test the workflow you just created to see AI in action!

1. Navigate to the **Actions** tab in your repository.

1. In the left sidebar, look for the **Ask AI** workflow in the workflow list and click on it.

1. Click the **Run workflow** button, keep the default branch selected, and click the green **Run workflow** button to trigger it.

   <img width="900" alt="run workflow manual trigger" src="https://github.com/user-attachments/assets/89d96ce7-ca5e-4f5f-b8d0-25ebd5cdc4d6" />

1. Wait for the workflow to complete and check the workflow run summary to see the AI's response displayed in a nicely formatted way.

1. As your workflow completes successfully, Mona will automatically prepare the next step in your learning journey!

<details>
<summary>Having trouble? 🤷</summary><br/>

- **Workflow fails to run**: Ensure the workflow is complete and properly yaml formatted, if it's not then:
  - Find the issue in the workflow and commit the changes again to `main` branch
  - Try running the workflow again
- **No AI response**: Make sure the `id: ai-response` is set on the AI Inference step and referenced correctly in the Display step
- **Authentication errors**: Confirm the `COPILOT_PAT` repository secret exists and its token has access to GitHub Copilot
- **Action not found**: Verify you're using the exact action name: `actions/ai-inference@v3`

</details>
