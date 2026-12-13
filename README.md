# full-stack-html

Demo HTML for Full Stack Development course

## Simple Comment

The home page embeds Simple Comment directly from `https://zesty-phoenix-52ffc8.netlify.app`. That deployment supplies the stylesheet, fonts, JavaScript and supporting modules. The widget derives the discussion ID from the page URL.

Build and deploy the comment service with `SIMPLE_COMMENT_API_URL=https://zesty-phoenix-52ffc8.netlify.app/.netlify/functions` before using the remote embed.

The service must trust `https://splendid-cassata-aee845.netlify.app` and enable partitioned sessions for this cross-site setup. See [Simple Comment configuration](https://github.com/rendall/simple-comment/blob/master/docs/CONFIGURATION.md#partitioned-sessions).
