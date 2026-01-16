# eslint-plugin-advanced-app

custom plugin for check fsd import

## Installation

You'll first need to install [ESLint](https://eslint.org/):

```sh
npm i eslint --save-dev
```

Next, install `eslint-plugin-advanced-app`:

```sh
npm install eslint-plugin-advanced-app --save-dev
```

## Usage

In your [configuration file](https://eslint.org/docs/latest/use/configure/configuration-files#configuration-file), import the plugin `eslint-plugin-advanced-app` and add `advanced-app` to the `plugins` key:

```js
import { defineConfig } from "eslint/config";
import advanced-app from "eslint-plugin-advanced-app";

export default defineConfig([
    {
        plugins: {
            advanced-app
        }
    }
]);
```


Then configure the rules you want to use under the `rules` key.

```js
import { defineConfig } from "eslint/config";
import advanced-app from "eslint-plugin-advanced-app";

export default defineConfig([
    {
        plugins: {
            advanced-app
        },
        rules: {
            "advanced-app/rule-name": "warn"
        }
    }
]);
```



## Configurations

<!-- begin auto-generated configs list -->
TODO: Run eslint-doc-generator to generate the configs list (or delete this section if no configs are offered).
<!-- end auto-generated configs list -->



## Rules

<!-- begin auto-generated rules list -->
TODO: Run eslint-doc-generator to generate the rules list.
<!-- end auto-generated rules list -->


