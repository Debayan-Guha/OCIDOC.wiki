# GEMINI

- **step 1:-** Add NodeSource Node.js v20 Repository

```bash
curl -fsSL https://rpm.nodesource.com/setup_20.x | sudo bash -
```
<img width="1363" height="436" alt="image" src="https://github.com/user-attachments/assets/e0397d70-d098-4051-bb36-ae977d58b5b8" />

- **step 2:-** Install Node.js & NPM

```bash
sudo dnf install -y nodejs
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c2aea51b-9205-4bc3-9f2b-1f0541997ac0" />

- **step 3:-** Install Gemini CLI

```bash
sudo npm install -g @google/gemini-cli
```
<img width="647" height="248" alt="image" src="https://github.com/user-attachments/assets/f6711b6b-2b1d-44a1-a5a9-4120a75aad55" />

- **step 4:-** Configure API Key and Trust Workspace

```bash
echo 'export GEMINI_API_KEY="YOUR_GEMINI_API_KEY"' >> ~/.bashrc
echo 'export GEMINI_CLI_TRUST_WORKSPACE=true' >> ~/.bashrc
source ~/.bashrc
```

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c000f1b5-8798-4e61-a974-b2b9532c07fd" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3837fade-9a9b-4bfe-b0c4-3c608cdc5370" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/343c25bd-d131-4cdb-b20c-0d2e9affb854" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/36a3f03f-0d8d-48b4-9d45-f6c89aae7ee8" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6335d69b-1d31-4c00-89b9-c29a242ee336" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/921fe01c-6ad5-46ab-9015-85370d663ed1" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b0b57859-9fd4-4dfc-b344-f129f02a7176" />
<img width="1137" height="272" alt="image" src="https://github.com/user-attachments/assets/507c4f7e-9471-4b10-ab73-348146fc34f4" />


- **step 5:-** Test Non-Interactive Mode

```bash
gemini -p "WRITE PROMPT HERE"
```
<img width="1362" height="491" alt="image" src="https://github.com/user-attachments/assets/7ce4c7c0-0125-4aff-b222-d0e1942ee31f" />


- **step 6:-** Test Interactive Mode

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6470f543-645e-42d2-bbc7-38e049bbbd2b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b2d19b23-1d7a-4f4b-8dcb-d3aff0529632" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0de256b8-165a-4b2d-880b-752320027a98" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4ccf065c-e2b9-4bf3-ab58-9b413081dde9" />
