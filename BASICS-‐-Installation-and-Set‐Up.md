## Installation and Set-Up
* **Ensure you have all necessary components in the right folder**
  * Downloading Node.js is dependent on your device and how you will run it (check it out [here](https://nodejs.org/en/download)).  
    * This guide will focus on local Linux installation via an `.xyz` binary file that was then relocated to another file and opened through running `tar -xJf [INSERT BINARY FILE]`.  
  * Specific troubleshooting should be done through communicating with Modelworks team members or searching the internet.

### TEST ACTIVITY - Make Your Own Next.JS App
* Run the following in your terminal:
```
npx create-next-app@latest
```
* Answer the following questions according to what you will be looking for:

*use your arrow keys to switch between 'No' or 'Yes'*

```
What is your project named? [INSERT NAME]
Would you like to use TypeScript? No / Yes
Would you like to use ESLint? No / Yes
Would you like to use Tailwind CSS? No / Yes
Would you like your code inside a `src/` directory? No / Yes
Would you like to use App Router? (recommended) No / Yes
Would you like to use Turbopack for `next dev`?  No / Yes
Would you like to customize the import alias (`@/*` by default)? No / Yes
What import alias would you like configured? @/*
```
* After this, you can move into your app directory (in order to access to `package.json` file):
```
cd [INSERT NAME]
```
* You might also need to run the following for a `.next` directory:
```
npm install next
```

* And then run the following:

you may need to run this with `--turbopack` if you have enabled this in the initial set-up (see the **step before the previous one**)*

```
npm run dev
```

* After this, you will be able to find your page at [http://localhost:3000/](http://localhost:3000/) (demonstration is below):
<img alt="image" src="https://github.com/user-attachments/assets/d6ccb410-6cb4-498b-8674-a0dd270ab907" />

* If port 3000 is unavailable, NextJS will automatically move to the next available one (in this case, it's port 3001):
<img alt="image" src="https://github.com/user-attachments/assets/f206d280-92dc-43fc-8d08-d29bf7f06159" />