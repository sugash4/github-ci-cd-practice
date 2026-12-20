# GitHub CI/CD Practice Project

A tiny Python calculator project for learning Git, GitHub and GitHub Actions.

## 1. Run it locally

```bash
python3 -m venv .venv
source .venv/bin/activate       # macOS/Linux
# On Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
python app.py
pytest -v
```

Expected test result: **5 passed**.

## 2. Push it to GitHub

Create an empty repository on GitHub named `github-ci-cd-practice`. Do not initialise it with a README, license or .gitignore (this folder already has those files).

From this project folder, run:

```bash
git init
git add .
git commit -m "Add calculator practice project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/github-ci-cd-practice.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.

## 3. Check that GitHub received your code

1. Open your repository on GitHub. You should see `app.py`, `test_app.py`, `requirements.txt`, and the `.github` folder.
2. Click **Actions**. A workflow named **Python CI** should start after the push.
3. Open the latest run, then open **Run Python tests**. The final step should show all 5 tests passing.
4. A green check means the workflow completed successfully. A red cross means a step failed; open it to read the error.

The workflow checks out the code that was pushed, installs Python and pytest, and runs the tests. It does not deploy a website or application yet.

## 4. Practise making changes

Try these one at a time:

- Change the output message in `app.py`, commit and push. Watch a new workflow run.
- Add a `power(a, b)` function and a test for it. Push again and confirm the new test runs.
- Temporarily change `assert add(2, 3) == 5` to `assert add(2, 3) == 999`. Push it and observe the workflow fail. Then restore the correct test and push again.
- Create a branch, make a change, push the branch and open a Pull Request into `main`. The same workflow should run for the pull request.

## What you are learning

- **Git** tracks changes in your local project.
- **GitHub** stores the remote repository.
- **GitHub Actions** runs the workflow on GitHub-hosted runners.
- **CI (Continuous Integration)** automatically checks your code when you push or open a pull request.
