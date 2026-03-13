## Developer Setup and Project Conventions

### Requirements

Ensure the following software is installed:

1. [Node.js](https://nodejs.org/en)
2. [Git](https://git-scm.com/)

### Steps

1. Run the following commands:

```
# setup the vulnerable version
git clone https://github.com/frostel-osu/cs46x-juice-shop.git --depth 1
cd cs46x-juice-shop
npm install

# setup the hardened version
git fetch origin hardened:hardened
git worktree add ../cs46x-juice-shop-hardened hardened
cd ../cs46x-juice-shop-hardened
npm install

# switch back to the vulnerable version (optional)
cd ../cs46x-juice-shop

# start the app
npm start
```
2. Navigate to `localhost:3000`.

### Notes

1. Both versions will try to run on port 3000. You will not be able to run them simultaneously without Docker or similar. This is a limitation of the original OWASP Juice Shop.