<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a338f32e-9372-4856-9265-05154b1eed78" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/abc7e355-8d59-434b-8ad9-711f6a8d4659" />

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/79a6f8d1-2cec-4508-b672-2c38cab44e96" />



# 1. OCI Service Network (Default)

- **What it is:** This is the standard, restricted mode.
- **What it does:** It allows your Cloud Shell session to communicate **only with other OCI resources** in your home region (like Compute instances, Databases, or Object Storage).
- **Why use it:** It is the safest option because it **blocks access to the public internet**. Use this for managing internal OCI resources without exposing your session to the web.

# 2. Public Network

- **What it is:** This mode unlocks full internet access for your Cloud Shell terminal.
- **What it does:** Allows you to run commands like `curl`, `git clone`, or `ping` to external websites.
- **Why use it:** Required for downloading software packages from public repositories or cloning code from GitHub directly inside Cloud Shell.

> **Note:** This must be specifically enabled by your administrator via an Identity policy; it is not available by default.

# 3. Private Network (Ephemeral Private Network)

- **What it is:** This allows you to connect your Cloud Shell to a specific **private subnet** inside your Virtual Cloud Network (VCN).
- **What it does:** It attaches your Cloud Shell session to your VCN, giving it a private IP address.
- **Why use it:** This is for **troubleshooting private resources**. You use this when you cannot assign a public IP to a server (or want to keep it private) but need to SSH into it or manage it.

> **Note:** The "Ephemeral" part means this specific connection is **temporary** and only lasts for the duration of your Cloud Shell session.





<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/23909fb3-cf31-432f-aff8-d311b2cbd1fe" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2c2f0ed0-93c7-4ce2-8a6f-ca01c58fcb60" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c1fa1afe-92cb-4547-b012-8df507219c5a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b689ade9-62c3-4bd0-bb51-3779c24ef574" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1d73b0eb-5a14-43b0-9c62-bf3d5c0c2f14" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/677eac14-5395-4220-9acb-4b3bb69eb0f3" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9f3daa70-cf51-4083-adf5-380a2105916f" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2c0f4180-c7f7-4510-9176-2d259e18e579" />













