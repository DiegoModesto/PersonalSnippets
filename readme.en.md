# Snippets and Tools

[🇧🇷 Português](readme.md) | 🇺🇸 English

This repository contains snippets and tools for day-to-day work on NetSuite projects (SuiteScript 2.1 / SuiteCloud SDF).

## Snippets :: Visual Studio Code

Based on the [Visual Studio Code](https://code.visualstudio.com/docs/editor/userdefinedsnippets) documentation and on [SuiteScript 2.x Script Types](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/chapter_4387172495.html).

### Installation

1. Open the Command Palette (`Ctrl + Shift + P` on Windows / `Command + Shift + P` on macOS).
2. Type **Snippets: Configure Snippets** and select **New Global Snippets file...**.
3. Give it a name (e.g. `netsuite`). VS Code creates `netsuite.code-snippets`.
4. Replace its content with [`Snippets/NetSuiteSnippets.json`](Snippets/NetSuiteSnippets.json) and save.

> It must be a **global** file (`.code-snippets`): each snippet sets a `scope` (`javascript`, `typescript` or `xml`) and only shows up in the matching file type.

### Usage

1. In a `.js`, `.ts` or `.xml` file, type the **prefix** (e.g. `nsUserEvent`) and pick it from IntelliSense (`Enter` or `Tab`).
   - If the suggestion does not show up, press `Ctrl + Space`.
2. Use `Tab` / `Shift + Tab` to move between the editable fields (*placeholders*). Fields with the same number are edited together (e.g. the script and deployment `scriptid` in the XML).
3. Fields with a list (e.g. script type, `loglevel`, `status` in the XML) open a choice menu.
4. The cursor ends at the position marked `█` in the examples below — usually inside the first entry point.

### Conventions

- `ns*` prefix = JavaScript (AMD `define`), `ts*` prefix = TypeScript (ES modules, compiled to AMD).
- Every script uses `@NApiVersion 2.1` and `@NModuleScope SameAccount`.
- TypeScript snippets use the [`@hitc/netsuite-types`](https://www.npmjs.com/package/@hitc/netsuite-types) types (`EntryPoints.*`), so each entry point's `context` is already typed.
- Client Script validation entry points (`saveRecord`, `validateField`, `validateLine`, `validateInsert`, `validateDelete`) return `true` — otherwise NetSuite blocks the action.
- RESTlets return a response body (`JSON.stringify({})`); in TypeScript, `delete_` is exported as `delete`.
- The Map/Reduce `summarize` already logs the errors from the `getInputData`, `map` and `reduce` stages.

### Quick reference

| Prefix | Description | Language |
|---|---|---|
| `nsInject` | Console: Inject NetSuite Modules | javascript,typescript |
| `tsImportCustom` | Import: Custom Module - TypeScript | typescript |
| `tsImportSearch` | Import: N/search - TypeScript | typescript |
| `tsImportRecord` | Import: N/record - TypeScript | typescript |
| `tsImportQuery` | Import: N/query - TypeScript | typescript |
| `tsImportFile` | Import: N/file - TypeScript | typescript |
| `tsImportHttps` | Import: N/https - TypeScript | typescript |
| `tsImportHttp` | Import: N/http - TypeScript | typescript |
| `tsInterface` | Interface - TypeScript | typescript |
| `nsModule` | Custom Module - JavaScript | javascript |
| `tsModule` | Custom Module - TypeScript | typescript |
| `nsSchedule` | Scheduled Script - JavaScript | javascript |
| `tsSchedule` | Scheduled Script - TypeScript | typescript |
| `nsClientScript` | Client Script - JavaScript | javascript |
| `tsClientScript` | Client Script - TypeScript | typescript |
| `nsUserEvent` | User Event Script - JavaScript | javascript |
| `tsUserEvent` | User Event Script - TypeScript | typescript |
| `nsMapReduce` | Map/Reduce Script - JavaScript | javascript |
| `tsMapReduce` | Map/Reduce Script - TypeScript | typescript |
| `nsSuitelet` | Suitelet - JavaScript | javascript |
| `tsSuitelet` | Suitelet - TypeScript | typescript |
| `nsRestlet` | RESTlet - JavaScript | javascript |
| `tsRestlet` | RESTlet - TypeScript | typescript |
| `nsEventSubscriber` | Event Subscriber - JavaScript | javascript |
| `tsEventSubscriber` | Event Subscriber - TypeScript | typescript |
| `nsMassUpdate` | Mass Update Script - JavaScript | javascript |
| `tsMassUpdate` | Mass Update Script - TypeScript | typescript |
| `nsPortlet` | Portlet Script - JavaScript | javascript |
| `tsPortlet` | Portlet Script - TypeScript | typescript |
| `nsWorkflowAction` | Workflow Action Script - JavaScript | javascript |
| `tsWorkflowAction` | Workflow Action Script - TypeScript | typescript |
| `nsBundleInstall` | Bundle Installation Script - JavaScript | javascript |
| `tsBundleInstall` | Bundle Installation Script - TypeScript | typescript |
| `nsSdfInstall` | SDF Installation Script - JavaScript | javascript |
| `tsSdfInstall` | SDF Installation Script - TypeScript | typescript |
| `nsCustomScript` | SDF Script Object with Deployment - XML | xml |

### Examples

Each example shows the code generated when the snippet is expanded with its default values.

#### Utilities

<details>
<summary><code>nsInject</code> — Console: Inject NetSuite Modules</summary>

Loads the N/* modules into global variables for debugging in the browser console.

```js
var record, search, query, format, http, https, runtime, urlmod;
require(['N/record', 'N/search', 'N/query', 'N/format', 'N/http', 'N/https', 'N/runtime', 'N/url'], (...modules) => {
    [record, search, query, format, http, https, runtime, urlmod] = modules;
});
```

</details>

<details>
<summary><code>tsInterface</code> — Interface - TypeScript</summary>

Exported TypeScript interface.

```ts
export interface IName {
    █
}
```

</details>

#### Imports (TypeScript)

<details>
<summary><code>tsImportCustom</code> — Import: Custom Module - TypeScript</summary>

Import a custom module.

```ts
import * as name from './path';
```

</details>

<details>
<summary><code>tsImportSearch</code> — Import: N/search - TypeScript</summary>

Import the N/search module.

```ts
import * as search from 'N/search';
```

</details>

<details>
<summary><code>tsImportRecord</code> — Import: N/record - TypeScript</summary>

Import the N/record module.

```ts
import * as record from 'N/record';
```

</details>

<details>
<summary><code>tsImportQuery</code> — Import: N/query - TypeScript</summary>

Import the N/query module.

```ts
import * as query from 'N/query';
```

</details>

<details>
<summary><code>tsImportFile</code> — Import: N/file - TypeScript</summary>

Import the N/file module.

```ts
import * as file from 'N/file';
```

</details>

<details>
<summary><code>tsImportHttps</code> — Import: N/https - TypeScript</summary>

Import the N/https module.

```ts
import * as https from 'N/https';
```

</details>

<details>
<summary><code>tsImportHttp</code> — Import: N/http - TypeScript</summary>

Import the N/http module.

```ts
import * as http from 'N/http';
```

</details>

#### Script Types

<details>
<summary><code>nsModule</code> — Custom Module - JavaScript</summary>

SuiteScript 2.1 custom module (AMD).

```js
/**
 * @NApiVersion 2.1
 * @NModuleScope SameAccount
 */
define([], () => {

    const execute = () => {
        █
    };

    return {
        execute
    };
});
```

</details>

<details>
<summary><code>tsModule</code> — Custom Module - TypeScript</summary>

SuiteScript 2.1 custom module.

```ts
/**
 * @NApiVersion 2.1
 * @NModuleScope SameAccount
 */

export const execute = (): void => {
    █
};
```

</details>

<details>
<summary><code>nsSchedule</code> — Scheduled Script - JavaScript</summary>

Scheduled Script SuiteScript 2.1.

```js
/**
 * @NApiVersion 2.1
 * @NScriptType ScheduledScript
 * @NModuleScope SameAccount
 */
define(['N/log'], (log) => {

    const execute = (context) => {
        █
    };

    return {
        execute
    };
});
```

</details>

<details>
<summary><code>tsSchedule</code> — Scheduled Script - TypeScript</summary>

Scheduled Script SuiteScript 2.1.

```ts
/**
 * @NApiVersion 2.1
 * @NScriptType ScheduledScript
 * @NModuleScope SameAccount
 */

import * as log from 'N/log';
import type { EntryPoints } from 'N/types';

export const execute: EntryPoints.Scheduled.execute = (context) => {
    █
};
```

</details>

<details>
<summary><code>nsClientScript</code> — Client Script - JavaScript</summary>

Client Script SuiteScript 2.1 (validation entry points return true).

```js
/**
 * @NApiVersion 2.1
 * @NScriptType ClientScript
 * @NModuleScope SameAccount
 */
define(['N/log'], (log) => {

    const pageInit = (context) => {
        █
    };

    const saveRecord = (context) => {
        return true;
    };

    const validateField = (context) => {
        return true;
    };

    const fieldChanged = (context) => {};

    const postSourcing = (context) => {};

    const lineInit = (context) => {};

    const validateDelete = (context) => {
        return true;
    };

    const validateInsert = (context) => {
        return true;
    };

    const validateLine = (context) => {
        return true;
    };

    const sublistChanged = (context) => {};

    return {
        pageInit,
        saveRecord,
        validateField,
        fieldChanged,
        postSourcing,
        lineInit,
        validateDelete,
        validateInsert,
        validateLine,
        sublistChanged
    };
});
```

</details>

<details>
<summary><code>tsClientScript</code> — Client Script - TypeScript</summary>

Client Script SuiteScript 2.1 (validation entry points return true).

```ts
/**
 * @NApiVersion 2.1
 * @NScriptType ClientScript
 * @NModuleScope SameAccount
 */

import * as log from 'N/log';
import type { EntryPoints } from 'N/types';

export const pageInit: EntryPoints.Client.pageInit = (context) => {
    █
};

export const saveRecord: EntryPoints.Client.saveRecord = (context) => {
    return true;
};

export const validateField: EntryPoints.Client.validateField = (context) => {
    return true;
};

export const fieldChanged: EntryPoints.Client.fieldChanged = (context) => {};

export const postSourcing: EntryPoints.Client.postSourcing = (context) => {};

export const lineInit: EntryPoints.Client.lineInit = (context) => {};

export const validateDelete: EntryPoints.Client.validateDelete = (context) => {
    return true;
};

export const validateInsert: EntryPoints.Client.validateInsert = (context) => {
    return true;
};

export const validateLine: EntryPoints.Client.validateLine = (context) => {
    return true;
};

export const sublistChanged: EntryPoints.Client.sublistChanged = (context) => {};
```

</details>

<details>
<summary><code>nsUserEvent</code> — User Event Script - JavaScript</summary>

User Event Script SuiteScript 2.1.

```js
/**
 * @NApiVersion 2.1
 * @NScriptType UserEventScript
 * @NModuleScope SameAccount
 */
define(['N/log'], (log) => {

    const beforeLoad = (context) => {
        █
    };

    const beforeSubmit = (context) => {};

    const afterSubmit = (context) => {};

    return {
        beforeLoad,
        beforeSubmit,
        afterSubmit
    };
});
```

</details>

<details>
<summary><code>tsUserEvent</code> — User Event Script - TypeScript</summary>

User Event Script SuiteScript 2.1.

```ts
/**
 * @NApiVersion 2.1
 * @NScriptType UserEventScript
 * @NModuleScope SameAccount
 */

import * as log from 'N/log';
import type { EntryPoints } from 'N/types';

export const beforeLoad: EntryPoints.UserEvent.beforeLoad = (context) => {
    █
};

export const beforeSubmit: EntryPoints.UserEvent.beforeSubmit = (context) => {};

export const afterSubmit: EntryPoints.UserEvent.afterSubmit = (context) => {};
```

</details>

<details>
<summary><code>nsMapReduce</code> — Map/Reduce Script - JavaScript</summary>

Map/Reduce Script SuiteScript 2.1.

```js
/**
 * @NApiVersion 2.1
 * @NScriptType MapReduceScript
 * @NModuleScope SameAccount
 */
define(['N/log'], (log) => {

    const getInputData = (context) => {
        █
    };

    const map = (context) => {};

    const reduce = (context) => {};

    const summarize = (summary) => {
        if (summary.inputSummary.error) {
            log.error({ title: 'getInputData', details: summary.inputSummary.error });
        }
        summary.mapSummary.errors.iterator().each((key, error) => {
            log.error({ title: `map: ${key}`, details: error });
            return true;
        });
        summary.reduceSummary.errors.iterator().each((key, error) => {
            log.error({ title: `reduce: ${key}`, details: error });
            return true;
        });
    };

    return {
        getInputData,
        map,
        reduce,
        summarize
    };
});
```

</details>

<details>
<summary><code>tsMapReduce</code> — Map/Reduce Script - TypeScript</summary>

Map/Reduce Script SuiteScript 2.1.

```ts
/**
 * @NApiVersion 2.1
 * @NScriptType MapReduceScript
 * @NModuleScope SameAccount
 */

import * as log from 'N/log';
import type { EntryPoints } from 'N/types';

export const getInputData: EntryPoints.MapReduce.getInputData = (context) => {
    █
};

export const map: EntryPoints.MapReduce.map = (context) => {};

export const reduce: EntryPoints.MapReduce.reduce = (context) => {};

export const summarize: EntryPoints.MapReduce.summarize = (summary) => {
    if (summary.inputSummary.error) {
        log.error({ title: 'getInputData', details: summary.inputSummary.error });
    }
    summary.mapSummary.errors.iterator().each((key, error) => {
        log.error({ title: `map: ${key}`, details: error });
        return true;
    });
    summary.reduceSummary.errors.iterator().each((key, error) => {
        log.error({ title: `reduce: ${key}`, details: error });
        return true;
    });
};
```

</details>

<details>
<summary><code>nsSuitelet</code> — Suitelet - JavaScript</summary>

Suitelet SuiteScript 2.1.

```js
/**
 * @NApiVersion 2.1
 * @NScriptType Suitelet
 * @NModuleScope SameAccount
 */
define(['N/log'], (log) => {

    const onRequest = (context) => {
        █
    };

    return {
        onRequest
    };
});
```

</details>

<details>
<summary><code>tsSuitelet</code> — Suitelet - TypeScript</summary>

Suitelet SuiteScript 2.1.

```ts
/**
 * @NApiVersion 2.1
 * @NScriptType Suitelet
 * @NModuleScope SameAccount
 */

import * as log from 'N/log';
import type { EntryPoints } from 'N/types';

export const onRequest: EntryPoints.Suitelet.onRequest = (context) => {
    █
};
```

</details>

<details>
<summary><code>nsRestlet</code> — RESTlet - JavaScript</summary>

RESTlet SuiteScript 2.1.

```js
/**
 * @NApiVersion 2.1
 * @NScriptType Restlet
 * @NModuleScope SameAccount
 */
define(['N/log'], (log) => {

    const _get = (requestParams) => {
        █
        return JSON.stringify({});
    };

    const _post = (requestBody) => {
        return JSON.stringify({});
    };

    const _put = (requestBody) => {
        return JSON.stringify({});
    };

    const _delete = (requestParams) => {
        return JSON.stringify({});
    };

    return {
        get: _get,
        post: _post,
        put: _put,
        delete: _delete
    };
});
```

</details>

<details>
<summary><code>tsRestlet</code> — RESTlet - TypeScript</summary>

RESTlet SuiteScript 2.1 (delete_ is exported as 'delete').

```ts
/**
 * @NApiVersion 2.1
 * @NScriptType Restlet
 * @NModuleScope SameAccount
 */

import * as log from 'N/log';
import type { EntryPoints } from 'N/types';

export const get: EntryPoints.RESTlet.get = (requestParams) => {
    █
    return JSON.stringify({});
};

export const post: EntryPoints.RESTlet.post = (requestBody) => {
    return JSON.stringify({});
};

export const put: EntryPoints.RESTlet.put = (requestBody) => {
    return JSON.stringify({});
};

const delete_: EntryPoints.RESTlet.delete_ = (requestParams) => {
    return JSON.stringify({});
};
export { delete_ as delete };
```

</details>

<details>
<summary><code>nsEventSubscriber</code> — Event Subscriber - JavaScript</summary>

Event Subscriber SuiteScript 2.1.

```js
/**
 * @NApiVersion 2.1
 * @NScriptType EventSubscriber
 * @NModuleScope SameAccount
 */
define(['N/log'], (log) => {

    const handle = async (options) => {
        █
    };

    return {
        handle
    };
});
```

</details>

<details>
<summary><code>tsEventSubscriber</code> — Event Subscriber - TypeScript</summary>

Event Subscriber SuiteScript 2.1.

```ts
/**
 * @NApiVersion 2.1
 * @NScriptType EventSubscriber
 * @NModuleScope SameAccount
 */

import * as log from 'N/log';

export const handle = async (options: any): Promise<void> => {
    █
};
```

</details>

<details>
<summary><code>nsMassUpdate</code> — Mass Update Script - JavaScript</summary>

Mass Update Script SuiteScript 2.1.

```js
/**
 * @NApiVersion 2.1
 * @NScriptType MassUpdateScript
 * @NModuleScope SameAccount
 */
define(['N/log'], (log) => {

    const each = (params) => {
        // params.type / params.id identify the record
        █
    };

    return {
        each
    };
});
```

</details>

<details>
<summary><code>tsMassUpdate</code> — Mass Update Script - TypeScript</summary>

Mass Update Script SuiteScript 2.1.

```ts
/**
 * @NApiVersion 2.1
 * @NScriptType MassUpdateScript
 * @NModuleScope SameAccount
 */

import * as log from 'N/log';
import type { EntryPoints } from 'N/types';

export const each: EntryPoints.MassUpdate.each = (params) => {
    // params.type / params.id identify the record
    █
};
```

</details>

<details>
<summary><code>nsPortlet</code> — Portlet Script - JavaScript</summary>

Portlet Script SuiteScript 2.1.

```js
/**
 * @NApiVersion 2.1
 * @NScriptType Portlet
 * @NModuleScope SameAccount
 */
define(['N/log'], (log) => {

    const render = (params) => {
        const portlet = params.portlet;
        portlet.title = 'Portlet Title';
        █
    };

    return {
        render
    };
});
```

</details>

<details>
<summary><code>tsPortlet</code> — Portlet Script - TypeScript</summary>

Portlet Script SuiteScript 2.1.

```ts
/**
 * @NApiVersion 2.1
 * @NScriptType Portlet
 * @NModuleScope SameAccount
 */

import * as log from 'N/log';
import type { EntryPoints } from 'N/types';

export const render: EntryPoints.Portlet.render = (params) => {
    const portlet = params.portlet;
    portlet.title = 'Portlet Title';
    █
};
```

</details>

<details>
<summary><code>nsWorkflowAction</code> — Workflow Action Script - JavaScript</summary>

Workflow Action Script SuiteScript 2.1 (the return value is saved to the 'Store Result In' field).

```js
/**
 * @NApiVersion 2.1
 * @NScriptType WorkflowActionScript
 * @NModuleScope SameAccount
 */
define(['N/log'], (log) => {

    const onAction = (context) => {
        █
    };

    return {
        onAction
    };
});
```

</details>

<details>
<summary><code>tsWorkflowAction</code> — Workflow Action Script - TypeScript</summary>

Workflow Action Script SuiteScript 2.1 (the return value is saved to the 'Store Result In' field).

```ts
/**
 * @NApiVersion 2.1
 * @NScriptType WorkflowActionScript
 * @NModuleScope SameAccount
 */

import * as log from 'N/log';
import type { EntryPoints } from 'N/types';

export const onAction: EntryPoints.WorkflowAction.onAction = (context) => {
    █
};
```

</details>

<details>
<summary><code>nsBundleInstall</code> — Bundle Installation Script - JavaScript</summary>

Bundle Installation Script SuiteScript 2.1.

```js
/**
 * @NApiVersion 2.1
 * @NScriptType BundleInstallationScript
 * @NModuleScope SameAccount
 */
define(['N/log'], (log) => {

    const beforeInstall = (params) => {
        █
    };

    const afterInstall = (params) => {};

    const beforeUpdate = (params) => {};

    const afterUpdate = (params) => {};

    const beforeUninstall = (params) => {};

    return {
        beforeInstall,
        afterInstall,
        beforeUpdate,
        afterUpdate,
        beforeUninstall
    };
});
```

</details>

<details>
<summary><code>tsBundleInstall</code> — Bundle Installation Script - TypeScript</summary>

Bundle Installation Script SuiteScript 2.1.

```ts
/**
 * @NApiVersion 2.1
 * @NScriptType BundleInstallationScript
 * @NModuleScope SameAccount
 */

import * as log from 'N/log';
import type { EntryPoints } from 'N/types';

export const beforeInstall: EntryPoints.BundleInstallation.beforeInstall = (params) => {
    █
};

export const afterInstall: EntryPoints.BundleInstallation.afterInstall = (params) => {};

export const beforeUpdate: EntryPoints.BundleInstallation.beforeUpdate = (params) => {};

export const afterUpdate: EntryPoints.BundleInstallation.afterUpdate = (params) => {};

export const beforeUninstall: EntryPoints.BundleInstallation.beforeUninstall = (params) => {};
```

</details>

<details>
<summary><code>nsSdfInstall</code> — SDF Installation Script - JavaScript</summary>

SDF Installation Script SuiteScript 2.1 (run via deploy.xml).

```js
/**
 * @NApiVersion 2.1
 * @NScriptType SDFInstallationScript
 * @NModuleScope SameAccount
 */
define(['N/log'], (log) => {

    const run = (context) => {
        // context.fromVersion / context.toVersion
        █
    };

    return {
        run
    };
});
```

</details>

<details>
<summary><code>tsSdfInstall</code> — SDF Installation Script - TypeScript</summary>

SDF Installation Script SuiteScript 2.1 (run via deploy.xml).

```ts
/**
 * @NApiVersion 2.1
 * @NScriptType SDFInstallationScript
 * @NModuleScope SameAccount
 */

import * as log from 'N/log';
import type { EntryPoints } from 'N/types';

export const run: EntryPoints.SDFInstallation.run = (context) => {
    // context.fromVersion / context.toVersion
    █
};
```

</details>

#### SDF (XML)

<details>
<summary><code>nsCustomScript</code> — SDF Script Object with Deployment - XML</summary>

SDF Client/User Event Script object with deployment.

```xml
<clientscript scriptid="customscript_name">
    <description>Description</description>
    <isinactive>F</isinactive>
    <name>Script Name</name>
    <notifyadmins>F</notifyadmins>
    <notifyemails></notifyemails>
    <notifyowner>T</notifyowner>
    <notifyuser>F</notifyuser>
    <scriptfile>[/SuiteScripts/path/file.js]</scriptfile>
    <scriptdeployments>
        <scriptdeployment scriptid="customdeploy_name">
            <allemployees>F</allemployees>
            <alllocalizationcontexts>T</alllocalizationcontexts>
            <allpartners>F</allpartners>
            <allroles>T</allroles>
            <audslctrole></audslctrole>
            <eventtype></eventtype>
            <executioncontext>ACTION|ADVANCEDREVREC|BANKCONNECTIVITY|BANKSTATEMENTPARSER|BUNDLEINSTALLATION|CLIENT|CONSOLRATEADJUSTOR|CSVIMPORT|CUSTOMGLLINES|CUSTOMMASSUPDATE|DATASETBUILDER|DEBUGGER|EMAILCAPTURE|FICONNECTIVITY|FIPARSER|MAPREDUCE|OTHER|PAYMENTGATEWAY|PAYMENTPOSTBACK|PLATFORMEXTENSION|PORTLET|PROMOTIONS|RECORDACTION|RESTLET|RESTWEBSERVICES|SCHEDULED|SDFINSTALLATION|SHIPPINGPARTNERS|SUITELET|TAXCALCULATION|USEREVENT|USERINTERFACE|WEBSERVICES|WORKBOOKBUILDER|WORKFLOW</executioncontext>
            <isdeployed>T</isdeployed>
            <loglevel>DEBUG</loglevel>
            <recordtype>SALESORDER</recordtype>
            <status>TESTING</status>
        </scriptdeployment>
    </scriptdeployments>
</clientscript>
```

</details>

## Snippets :: WebStorm

Based on the [JetBrains WebStorm](https://blog.jetbrains.com/webstorm/2018/01/using-and-creating-code-snippets/#work_with_live_templates) documentation.

In WebStorm, snippets are called *Live Templates*; they were exported to the ZIP file in the `Snippets` folder.

### Windows or macOS

```path
  File -> Manage IDE Settings -> Import Settings
  [Select the file Snippets/settings.zip]
```

## Tasks :: Visual Studio Code

Visual Studio Code supports custom Tasks that help with day-to-day work.

### Installation

```path
  Windows: CTRL + SHIFT + P
  MacOS: Command + SHIFT + P

  [Type] Tasks: Configure Task
  [Select] Create tasks.json

  Copy and paste the content of Tasks/tasks.json
```

### Details

#### TypeScript Compile Watch

Starts `tsc` in watch mode, so every change to the source code is compiled right away to the `outDir` set in your `tsconfig`.

#### Upload JavaScript to NetSuite

This task automatically uploads the current file, following the folder structure.
For example, when editing a file at:

```bash
src/FileCabinet/SuiteScripts/<Project Name>/_EntryPoints/<File Name>.js
```

The task uses the SuiteCloud CLI to upload the file to:

```bash
suitecloud file:upload --paths "/SuiteScripts/<Project Name>/_EntryPoints/<File Name>.js"
```

#### Upload TypeScript to NetSuite

This task automatically uploads the compiled file that matches the open `.ts`. It reads `compilerOptions.rootDir` and `outDir` from `tsconfig.json` (defaults: `src/Source` and `src/FileCabinet/SuiteScripts`) to build the File Cabinet path, so it works both with `outDir` set to `src/FileCabinet/SuiteScripts` and with one folder per project (e.g. `src/FileCabinet/SuiteScripts/MyProject`, as in projects created by `nsk init`). The `.js` must already be compiled.

For example:

```bash
src/Source/<Project Name>/_EntryPoints/<File Name>.ts
```

The task uses the SuiteCloud CLI to upload the file to:

```bash
suitecloud file:upload --paths "/SuiteScripts/<Project Name>/_EntryPoints/<File Name>.js"
```
