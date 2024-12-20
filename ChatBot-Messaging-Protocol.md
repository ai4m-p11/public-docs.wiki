### ChatBot Messaging Protocol

#### API endpoints

##### `/v2`

This is the default endpoint to which chatbot clients should send messaging requests. 

> Please note: the old `/` endpoint is deprecated. New applications should use this endpoint instead.

- Request
  - method: HTTP `POST` 
  - request body: 
    - format: JSON
    - fields:
      - `user_id`: The user ID of the user who is asking the question. Optional
      - `user_name`: The user name of the user who is asking the question. Optional
      - `user_email`: The user email of the user who is asking the question. Optional
      - `conversation_id`: The conversation id of the conversation between the user and the chatbot. Compulsory.
      - `pathname`: The pathname of the current page the user is on. Optional
      - `search`: The search query of the current page the user is on. Optional
      - `question`: The user inquiry/question
      - `chat_history`: all message history in this conversation. 
        - each item in the list has two fields: 
          - `type`: string. (either `human` or `ai`).
          - `content`: string. the content of the message. 
        - Please note: once the request is received at endpoint, the `chat_history` will be auto-deserialized as a list of tuples which matches the langchain-supported message structure. e.g. `[{"type": "human", "hello"}]` will be deserialized as `list(("human", "hello"))`
      - assistant_name: the current serving assistant. when this value presents and is a valid assistant name, the main router will route the request to the nominated assistant directly.
      - conversation_data:
        - type: `Record<string,any>`
        - At any time of the chain processing, we can send a `SET_CONVERSATION_DATA` message to store any serializable data at the chatbot client. All future requests from the chatbot client should carry this data.
- Response
  - [Server-sent Event stream format](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events#event_stream_format)
  - See section `Messaging Response` for more details

##### `/v2/assistants`

Retrieves a list of names of all available assistants.

- Request: HTTP `GET` request
- Response: JSON. `string[]`

##### `/`

This is the obsolete endpoint that offers similar functionalities (not all features are supported) before `/v2` endpoint is implemented. New applications should use this endpoint instead.

Any chatbot client should send the user message in plain text (mime: plain/text) format in the request body of an HTTP POST request.

The HTTP POST request carries the following request headers:

- "x-magda-chat-conversation-id": a conversation ID in uuid format. Will only change when client refresh the browser or reset conversation.
- "x-magda-chat-user-id": user's Magda id. Could be empty string if the user haven't logged in.
  - Our test site hardcoded my account's API key. Thus, always stay logged in.
- "x-magda-chat-user-name": user's name. If the user haven't logged in, it would be "Anonymous User"
- "x-magda-chat-user-email": user's email. Could be empty string if the user haven't logged in or the user has no email.
- "x-magda-chat-pathname": the url pathname of the page where user launch the chatbot. you can use this to predict where (e.g. on a particular dataset page or home page etc.) users asked the questions. 
- "x-magda-chat-search": the url search query part (e.g. ?q=xxxx) of the page where user launch the chatbot. Provide further information of users' action prior to asking questions.

This endpoint produces event stream in [Server-sent Event stream format](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events#event_stream_format) same as `/v2` endpoint. For more details see the section `Messaging Response`.

#### `Messaging Response`

