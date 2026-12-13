# full-stack-html

Demo HTML for Full Stack Development course

## Simple Comment

The home page embeds Simple Comment and sends comment requests to the independent service at `https://zesty-phoenix-52ffc8.netlify.app/.netlify/functions`. The client serves the widget files from `vendor/simple-comment/`. The widget derives the discussion ID from the page URL.

The bundled widget was built from [Simple Comment source at f1680ed](https://github.com/rendall-dev-Oy/simple-comment/tree/f1680ed3eff060939a0c401610a007a4cef2b064) using the command below in a checkout with the documented dependencies. The widget is distributed under the [GNU Affero General Public License](vendor/simple-comment/LICENSE).

```sh
SIMPLE_COMMENT_API_URL=https://zesty-phoenix-52ffc8.netlify.app/.netlify/functions yarn build:frontend --sourcemap hidden
```

When updating the widget, use the revision deployed by the comment service. Replace the JavaScript entry, stylesheet, and its referenced chunks together from the same build. See the [Simple Comment embedding instructions](https://github.com/rendall/simple-comment/blob/master/docs/INSTALLATION.md#embed-the-widget).

The service must trust `https://splendid-cassata-aee845.netlify.app` and enable partitioned sessions for this cross-site setup. See [Simple Comment configuration](https://github.com/rendall/simple-comment/blob/master/docs/CONFIGURATION.md#partitioned-sessions).
