# Contributing to Price Predictor

Thanks for helping! New contributors are welcome, including people making their first open source contribution.

## Pick a task

Start with an open [good first issue](https://github.com/aaryankasaudhan91-dev/Price-predictor/labels/good%20first%20issue). Comment on it before you begin, so two people don't do the same work. For anything not listed, open an issue first and describe the change.

## Set up

Fork the repository, clone your fork and make a branch:

```bash
git clone https://github.com/<your-username>/Price-predictor.git
cd Price-predictor
git switch -c fix/short-description
```

You need Python 3.9 or newer and Node.js 20.9 or newer.

```bash
pip install -r requirements.txt
cd frontend && npm install && cd ..
npm start
```

The website runs at http://localhost:3000 and the API at http://localhost:8000. The trained model is already in the repository, so you don't need to run the training script.

## Check your change

Run these from the project's main folder:

```bash
python -m unittest backend.test_validation
node --test frontend/tests/wake.test.cjs
cd frontend
npm run lint
npm run build
```

## Open a pull request

- Send it to the `main` branch and write `Fixes #<issue number>` in the description.
- Say what changed and which checks you ran.
- Add before and after screenshots if the change is visible.
- Keep it to one issue. Small pull requests are easier to review.
- Never commit passwords, API keys or `.env` files.

Stuck? Ask on the issue. Contributions are released under the project's [license](LICENSE).
