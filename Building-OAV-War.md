Find the `package.json` file in OAV code folder. The file has a list of build scripts:

`   "scripts": {`
     `...`
     `"build:edge2": "webpack --env.MODE=prod --env.project=edge --env.overlay=edge2",`
     `...`
   `},`

Running the command `npm run build:edge2` will therefore kick off the command "_**webpack --env.MODE=prod --env.project=edge --env.overlay=edge2**_" which will build OAV into a war using the edge project and edge3 environment overlay. The war will be in the dist folder once it is built. 