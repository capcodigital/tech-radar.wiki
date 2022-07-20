## Continuous Integration in Tech Radar

Builds are triggered and deployed in Cloudflare on push to all branches except `master`. The deployed URL is displayed on the PR. 
![Screenshot 2022-07-20 at 13 42 01](https://user-images.githubusercontent.com/91062034/179984640-8b445c33-2f41-478e-9c4b-4516aee38a04.png)

E2E tests are run on this deployed version.

**Additional info on how to retrieve Preview URL to run E2E tests:** [Cloudflare Preview URL](https://github.com/marketplace/actions/cloudflare-preview-url)

