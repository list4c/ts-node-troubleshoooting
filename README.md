Sample repository to diagnose the issue encountered with ts-node:

1. Clone repository: `git clone`
2. Install dependencies with `npm i`
3. Run the test script with ts-node `npx ts-node hello.ts` (no output)
4. Re-run with tsx: `npx ts-node hello.ts` (text output)
5. Add the default typescript config with `npx tsc --init`
6. Repeat step 3 - output is now present


Notes:
environment: Windows 11
Using nvm with node.js LTS - version (24.13.0)
Using Powershell with starship.rs, but retested on gitbash and command prompt with same result 