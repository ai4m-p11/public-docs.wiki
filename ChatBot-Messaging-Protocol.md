### ChatBot Messaging Protocol

The client will send the user message in plain text (mime: plain/text) format in the request body of a HTTP POST request.

The HTTP POST request carries the following request headers:

- "x-magda-chat-conversation-id": a conversation ID in uuid format. Will only change when client refresh the browser or reset conversation.
- "x-magda-chat-user-id": user's Magda id. Could be empty string if the user haven't logged in.
  - Our test site hardcoded my account's API key. Thus, always stay logged in.
- "x-magda-chat-user-name": user's name. If the user haven't logged in, it would be "Anonymous User"
- "x-magda-chat-user-email": user's email. Could be empty string if the user haven't logged in or the user has no email.
- "x-magda-chat-pathname": the url pathname of the page where user launch the chatbot. you can use this to predict where (e.g. on a particular dataset page or home page etc.) users asked the questions. 
- "x-magda-chat-search": the url search query part (e.g. ?q=xxxx) of the page where user launch the chatbot. Provide further information of users' action prior to asking questions.


The web client will expect the messaging backend respond the chatbot messaging in plain text (mime: plain/text) format in HTTP response body.
The message backend can respond plain text contains markdown content and the web client can render the message according to supported markdown specs. More details on supported markdown specs, please check wiki page: https://github.com/ai4m-p11/data-sharing-portal/wiki/ChatBot-Message-Rendering-Markdown-Support