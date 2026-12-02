# Snippets and Tools

🇧🇷 Português | [🇺🇸 English](readme.en.md)

Este repositório contém Snippets e Ferramentas para uso do dia a dia em projetos NetSuite (SuiteScript 2.1 / SuiteCloud SDF).

## Snippets :: Visual Studio Code

Seguindo a documentação do [Visual Studio Code](https://code.visualstudio.com/docs/editor/userdefinedsnippets) e a de [SuiteScript 2.x Script Types](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/chapter_4387172495.html).

### Instalação

1. Abra a paleta de comandos (`Ctrl + Shift + P` no Windows / `Command + Shift + P` no macOS).
2. Digite **Snippets: Configure Snippets** e selecione **New Global Snippets file...**.
3. Dê um nome (ex.: `netsuite`). O VS Code cria `netsuite.code-snippets`.
4. Substitua o conteúdo pelo de [`Snippets/NetSuiteSnippets.json`](Snippets/NetSuiteSnippets.json) e salve.

> É preciso usar um arquivo **global** (`.code-snippets`): cada snippet define `scope` (`javascript`, `typescript` ou `xml`) e só aparece no tipo de arquivo correspondente.

### Como usar

1. Em um arquivo `.js`, `.ts` ou `.xml`, digite o **prefixo** (ex.: `nsUserEvent`) e escolha o item no IntelliSense (`Enter` ou `Tab`).
   - Se a sugestão não aparecer, use `Ctrl + Space`.
2. Use `Tab` / `Shift + Tab` para navegar entre os campos editáveis (*placeholders*). Campos com o mesmo número são editados juntos (ex.: o `scriptid` do script e do deploy no XML).
3. Campos com lista (ex.: tipo do script, `loglevel`, `status` no XML) abrem um menu de escolha.
4. O cursor termina na posição marcada como `█` nos exemplos abaixo — normalmente dentro do primeiro entry point.

### Convenções

- Prefixo `ns*` = JavaScript (AMD `define`), prefixo `ts*` = TypeScript (ES modules, compilado para AMD).
- Todos os scripts usam `@NApiVersion 2.1` e `@NModuleScope SameAccount`.
- Os snippets TypeScript usam os tipos de [`@hitc/netsuite-types`](https://www.npmjs.com/package/@hitc/netsuite-types) (`EntryPoints.*`), então o `context` de cada entry point já vem tipado.
- Entry points de validação do Client Script (`saveRecord`, `validateField`, `validateLine`, `validateInsert`, `validateDelete`) retornam `true` — se não retornarem, o NetSuite bloqueia a ação.
- RESTlets retornam um corpo de resposta (`JSON.stringify({})`); no TypeScript, `delete_` é exportado como `delete`.
- O `summarize` do Map/Reduce já registra os erros das etapas `getInputData`, `map` e `reduce`.

### Referência rápida

| Prefixo | Descrição | Linguagem |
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

### Exemplos

Cada exemplo mostra o código gerado ao expandir o snippet com os valores padrão.

#### Utilitários

<details>
<summary><code>nsInject</code> — Console: Inject NetSuite Modules</summary>

Carrega os módulos N/* em variáveis globais para debug no console do navegador.

```js
var record, search, query, format, http, https, runtime, urlmod;
require(['N/record', 'N/search', 'N/query', 'N/format', 'N/http', 'N/https', 'N/runtime', 'N/url'], (...modules) => {
    [record, search, query, format, http, https, runtime, urlmod] = modules;
});
```

</details>

<details>
<summary><code>tsInterface</code> — Interface - TypeScript</summary>

Interface TypeScript exportada.

```ts
export interface IName {
    █
}
```

</details>

#### Imports (TypeScript)

<details>
<summary><code>tsImportCustom</code> — Import: Custom Module - TypeScript</summary>

Import de módulo customizado.

```ts
import * as name from './path';
```

</details>

<details>
<summary><code>tsImportSearch</code> — Import: N/search - TypeScript</summary>

Import do módulo N/search.

```ts
import * as search from 'N/search';
```

</details>

<details>
<summary><code>tsImportRecord</code> — Import: N/record - TypeScript</summary>

Import do módulo N/record.

```ts
import * as record from 'N/record';
```

</details>

<details>
<summary><code>tsImportQuery</code> — Import: N/query - TypeScript</summary>

Import do módulo N/query.

```ts
import * as query from 'N/query';
```

</details>

<details>
<summary><code>tsImportFile</code> — Import: N/file - TypeScript</summary>

Import do módulo N/file.

```ts
import * as file from 'N/file';
```

</details>

<details>
<summary><code>tsImportHttps</code> — Import: N/https - TypeScript</summary>

Import do módulo N/https.

```ts
import * as https from 'N/https';
```

</details>

<details>
<summary><code>tsImportHttp</code> — Import: N/http - TypeScript</summary>

Import do módulo N/http.

```ts
import * as http from 'N/http';
```

</details>

#### Script Types

<details>
<summary><code>nsModule</code> — Custom Module - JavaScript</summary>

Módulo customizado SuiteScript 2.1 (AMD).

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

Módulo customizado SuiteScript 2.1.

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

Client Script SuiteScript 2.1 (entry points de validação retornam true).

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

Client Script SuiteScript 2.1 (entry points de validação retornam true).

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

RESTlet SuiteScript 2.1 (delete_ é exportado como 'delete').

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
        // params.type / params.id identificam o registro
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
    // params.type / params.id identificam o registro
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

Workflow Action Script SuiteScript 2.1 (o retorno é gravado no campo 'Store Result In').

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

Workflow Action Script SuiteScript 2.1 (o retorno é gravado no campo 'Store Result In').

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

SDF Installation Script SuiteScript 2.1 (executado via deploy.xml).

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

SDF Installation Script SuiteScript 2.1 (executado via deploy.xml).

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

Objeto SDF de Client/User Event Script com deployment.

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

Seguindo a documentação do [JetBrains WebStorm](https://blog.jetbrains.com/webstorm/2018/01/using-and-creating-code-snippets/#work_with_live_templates).

No WebStorm, os snippets se chamam *Live Templates* e foram exportados para o arquivo ZIP na pasta `Snippets`.

### Windows ou macOS

```path
  File -> Manage IDE Settings -> Import Settings
  [Selecione o arquivo Snippets/settings.zip]
```

## Tasks :: Visual Studio Code

O Visual Studio Code trabalha com Tasks personalizáveis, que auxiliam nas tarefas do dia a dia.

### Instalação

```path
  Windows: CTRL + SHIFT + P
  MacOS: Command + SHIFT + P

  [Digite] Tasks: Configure Task
  [Selecione] Create tasks.json

  Copie e cole o conteúdo do arquivo Tasks/tasks.json
```

### Explicação

#### TypeScript Compile Watch

Inicia o `tsc` com o watch ativo. Isso garante que toda alteração no código-fonte seja compilada imediatamente para o `outDir` definido no `tsconfig`.

#### Upload JavaScript to NetSuite

Esta task sobe automaticamente o arquivo atual, seguindo a estrutura de pastas.
Por exemplo, ao editar um arquivo no caminho:

```bash
src/FileCabinet/SuiteScripts/<Nome do Projeto>/_EntryPoints/<Nome do Arquivo>.js
```

A task usa o SuiteCloud CLI para enviar o arquivo para:

```bash
suitecloud file:upload --paths "/SuiteScripts/<Nome do Projeto>/_EntryPoints/<Nome do Arquivo>.js"
```

#### Upload TypeScript to NetSuite

Esta task sobe automaticamente o arquivo compilado correspondente ao `.ts` aberto. Ela lê `compilerOptions.rootDir` e `outDir` do `tsconfig.json` (padrões: `src/Source` e `src/FileCabinet/SuiteScripts`) para montar o caminho no File Cabinet, então funciona tanto com `outDir` em `src/FileCabinet/SuiteScripts` quanto com uma pasta por projeto (ex.: `src/FileCabinet/SuiteScripts/MeuProjeto`, como nos projetos criados pelo `nsk init`). O `.js` precisa já ter sido compilado.

Por exemplo:

```bash
src/Source/<Nome do Projeto>/_EntryPoints/<Nome do Arquivo>.ts
```

A task usa o SuiteCloud CLI para enviar o arquivo para:

```bash
suitecloud file:upload --paths "/SuiteScripts/<Nome do Projeto>/_EntryPoints/<Nome do Arquivo>.js"
```
