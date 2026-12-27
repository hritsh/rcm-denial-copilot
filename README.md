<img src="./frontend/public/rcm-denial-copilot.svg" width="64" height="64" alt="" />

# rcm denial copilot

helps medical billers work out why an insurance claim got denied and what to do about it.

<img src="./frontend/public/demo.gif" alt="demo" width="800"/>

it's at [rcm-denial-copilot.vercel.app](https://rcm-denial-copilot.vercel.app/). the backend sleeps when nobody's using it, so the first load is slow, and the api key might be dead by now.

all the claims in it are made up. they're from [this synthetic dataset](https://www.kaggle.com/datasets/abuthahir1998/synthetic-healthcare-claims-dataset) on kaggle.

## what it does

**puts every claim in a table** you can sort and filter. it also turns procedure and diagnosis codes into words.

<img width="800" alt="the claims table" src="https://github.com/user-attachments/assets/fc85f7d9-c5c0-4c3f-9a3f-57ad2207d9c3" />

**explains a denial.** you get the likely cause, how to fix it, how to stop it happening again, which team should handle it, and a script for calling the insurer.

<img width="800" alt="one denial explained" src="https://github.com/user-attachments/assets/56c34132-bf13-4c06-8127-994b549dba08" />

**goes through all of them.** in autonomous mode it steps through every denied claim and suggests a fix, and you approve or skip each one.

<img width="800" alt="autonomous mode" src="https://github.com/user-attachments/assets/0d369f75-023c-4afa-944c-849e15b00a0a" />

## running it

backend, on port 8000:

```sh
cd backend
uv venv venv && source venv/bin/activate
uv pip install -r requirements.txt
cp .env.example .env    # add your gemini key
uv run main.py
```

frontend, on port 5173:

```sh
cd frontend
npm install
npm run dev
```

made with fastapi, gemini, react, shadcn/ui and tanstack table.
