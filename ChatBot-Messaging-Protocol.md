* [API endpoints](#api-endpoints)
* [Messaging Response](#messaging-response)
* [Expected Chatbot Client Messaging Support & Use Cases](#expected-chatbot-client-messaging-support--use-cases)


## API endpoints

### `/v2`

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

### `/v2/assistants`

Retrieves a list of names of all available assistants.

- Request: HTTP `GET` request
- Response: JSON. `string[]`

### `/` (Obsolete endpoint)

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

This endpoint produces an event stream in [Server-sent Event stream format](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events#event_stream_format) same as `/v2` endpoint. For more details see the section `Messaging Response`.

#### Assistant Chains & `input` data

Chatbot assistants are implemented as [langchain chains](https://python.langchain.com/api_reference/langchain/chains.html), which are sequences of operations or computations designed to perform a specific task by linking multiple components or steps together. 

Once a user inquiry has been routed to an assistant chain, the chain will receive the `input` data (type: `dict`) with the following fields:
- `user_id`: (str) The user ID of the user who is asking the question. Optional
- `user_name`: (str) The user name of the user who is asking the question. Optional
- `user_email`: (str) The user email of the user who is asking the question. Optional
- `conversation_id`: (str) The conversation id of the conversation between the user and the chatbot. Compulsory.
- `pathname`: (str) The pathname of the current page the user is on. Optional
- `search`: (str) The search query of the current page the user is on. Optional
- `question`: (str) The user inquiry/question. Compulsory.
- `chat_history`: (List[Tuple[str, str]]) all message history in this conversation. 
  - each item in the list is a tuple of message role (str; either `human` or `ai) & message content (str)
    -  this data structure is compatible with langchain's message data structure and can be directly passed through as `chat_history` placeholder in langchain prompt.
- `assistant_name`: the current serving assistant. when this value presents and is a valid assistant name, the main router will route the request to the nominated assistant directly. Empty string `""` means "auto-select assistant". i.e. router chain will decide which assistant to serve based on question and assistant description.
- `conversation_data`: (dict) the conversation data stored by the assistant previously within the same conversation.
  - At anytime of the chain processing, we can send a `SET_CONVERSATION_DATA` event message to store any serializable data at the chatbot client. All future requests from the chatbot client should carry this data. See `Messaging Response` section for more details.
- `output_queue`: (asyncio.Queue[EventMessage]): the output event message queue that allows a chain to emit event messages (described in section `Messaging Response`) anytime during the chain execution. e.g. you can send `EVENT_TYPE_PARTIAL_MSG` & `EVENT_TYPE_PARTIAL_MSG_FINISH` event to stream your response to the user.
- `command_queue`: (asyncio.Queue[EventMessage]): the external command queue that allows a chain to receive external instruction during the execution. Currently, only [CMD_TYPE_CANCEL](https://github.com/ai4m-p11/data-sharing-portal/blob/f96b180fba2ca7980701e8fb54945b0e781d1f9f/p11-chatbot-server/app/messaging.py#L98) command is implemented, which allow a chain to abort its execution upon request connection disconnection. e.g. The user wants to correct his previous instruction without waiting for the completion of the previous execution.

## Messaging Response

All chatbot messaging endpoint `v2` or `/` produces an event stream in [Server-sent Event stream format](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events#event_stream_format) as the response.

The input data (see Assistant Chains & `input` data section above) will be supplied to the serving assistant chain at the beginning of the chain execution. The `output_queue` field of the input data offers assistant chains an output event message queue facility, which allows an assistant chain to emit any of the following events one or more times during its execution.

e.g. you can emit an event in your chain like:
```python
from messaging import EventMessage, EVENT_TYPE_COMPLETE_MSG
await input["output_queue"].put(
  EventMessage(event=EVENT_TYPE_COMPLETE_MSG, data={"msg":"hello?"})
)
```

instead of accessing `output_queue` directly, some utility chains/functions are offered for different use cases in [messaging.py](https://github.com/ai4m-p11/data-sharing-portal/blob/main/p11-chatbot-server/app/messaging.py). e.g.:
- [stream_str_to_event_chain](https://github.com/ai4m-p11/data-sharing-portal/blob/f96b180fba2ca7980701e8fb54945b0e781d1f9f/p11-chatbot-server/app/messaging.py#L169): Convert a string output of upstream chain to a chain outputs a stream of EventMessage objects.
- [create_send_message_chain](https://github.com/ai4m-p11/data-sharing-portal/blob/f96b180fba2ca7980701e8fb54945b0e781d1f9f/p11-chatbot-server/app/messaging.py#L412): a chain emits `EVENT_TYPE_COMPLETE_MSG` event and pass-through its `input` data.
- [create_set_current_assistant_message_chain](https://github.com/ai4m-p11/data-sharing-portal/blob/f96b180fba2ca7980701e8fb54945b0e781d1f9f/p11-chatbot-server/app/messaging.py#L432C5-L432C47): a chain emits `SET_CURRENT_ASSISTANT` event and pass-through its `input` data.
 

The following event types are currently implemented:

- 1> `EVENT_TYPE_PARTIAL_MSG` & `EVENT_TYPE_PARTIAL_MSG_FINISH` via `stream_str_to_event_chain` Runnable 
  - stream the last LLM string messaging from the upstream chain
  - Will emit one or more EVENT_TYPE_PARTIAL_MSG events followed by an EVENT_TYPE_PARTIAL_MSG_FINISH event.
    - The EVENT_TYPE_PARTIAL_MSG events come with the following fields in their data payload (JSON format):
      - `id`: an UUID generated on the server side. would be consistent during one round of LLM generation
      - `msg`: the string content
    - The EVENT_TYPE_PARTIAL_MSG_FINISH events come with the following fields in their data payload:
      - `id`: an UUID generated on the server side. would be consistent during one round of LLM generation
  - You can use the `stream_str_to_event_chain` Runnable to auto-convert the upstream chain to an event stream
    - It will try its best to get upstream output in a stream fashion.
    - When it's impossible (e.g. the last LLM messaging ), it will emit a single EVENT_TYPE_PARTIAL_MSG event with the final output, followed by an EVENT_TYPE_PARTIAL_MSG_FINISH event.
    - Down the line, we should adjust all existing chains to finish their streaming behaviour 
 - 2> `EVENT_TYPE_AGENT_STEP` & `EVENT_TYPE_AGENT_STEP_FINISH` via `convert_to_agent_step_stream_chain` function. It can convert a chain (e.g. an AgentExecutor) into a chain output event stream
   - Will emit a stream of `EVENT_TYPE_AGENT_STEP` events followed by an `EVENT_TYPE_AGENT_STEP_FINISH` event.
   - EVENT_TYPE_AGENT_STEP events contain the intermediate steps data from the agentExecutor.
     -  The EVENT_TYPE_AGENT_STEP events come with the following fields in their data payload (JSON format):
       - `id`: an UUID generated on the server side. would be consistent during the whole agent execution
       - `step`: contains intermediate steps data. More see: https://python.langchain.com/v0.1/docs/modules/agents/how_to/streaming/#stream-intermediate-steps
   - The EVENT_TYPE_AGENT_STEP_FINISH events come with the following fields in their data payload:
     - `id`: an UUID generated on the server side. would be consistent during the whole agent execution
   - You can use the `convert_to_agent_step_stream_chain` Runnable to auto-convert the upstream agent executor to an event stream
 - 3> `EVENT_TYPE_RUN_LOG` & `EVENT_TYPE_RUN_LOG_FINISH` via `convert_to_run_log_stream_chain` Runnable
   - Convert a chain to a chain that emits a stream of EVENT_TYPE_RUN_LOG events followed by an EVENT_TYPE_RUN_LOG_FINISH event.
   - EVENT_TYPE_RUN_LOG events contain RunLog data (at raw max detailed level) collected from all parts of the running chain.
     - Due to the amount of data we collect, the data will be sent as JSON patches by default. i.e. only differences will be emitted
     - The EVENT_TYPE_RUN_LOG events come with the following fields in their data payload (JSON format):
       -  `id`: an UUID generated on the server side. would be consistent during the whole execution
       - `log`: the log data has two fields:
         - `patches`: JSON patches
         - `state`: the latest state of the all logs. By default, this field is turned off due to the amount of traffic 
     - More, see: https://python.langchain.com/v0.1/docs/modules/agents/how_to/streaming/#other-aproaches 
- 4> `EVENT_TYPE_COMPLETE_MSG` can be used to emit a complete message
  - The EVENT_TYPE_COMPLETE_MSG events come with the following fields in their data payload:
     - `msg`: the message string
- 5> `EVENT_TYPE_ERROR`: allow a chain to emit an error message to a chatbot client at any time.
  - data fields:
    - `error`: (str). a string message of the error.
  - Most time an assistant chain doesn't have to emit this event manually as any error/exception will be captured by the API server and the `EVENT_TYPE_ERROR` event will be emitted automatically.
- 6> `EVENT_TYPE_CLOSE`: an event indicates the chain processing is completed. This event doesn't support any data fields.
  - Assistant chains don't need to emit this event as it will be auto-emitted by the system once the execution of the chain is completed.
- 7> `EVENT_TYPE_PING`: An automated event used by the system to maintain the streaming HTTP connection. No need to manually emit.
- 8> `EVENT_TYPE_SET_CURRENT_ASSISTANT`
  - event data comes with the following field:
    - assistant_name: str; When set to empty string, it means auto-match an assistant to serve. when it happens, the chatbot client should indicate the current serving assistant as "auto-match" on the UI. The main router backend should try to determine the best serving assistant based on the question & job description.
      - The chatbot client should always send back the current `assistant_name` (empty string "" if it's on auto-select mode) to the API as part of the request data. At the backend, the `assistant_name` will be supplied as part of input data flow through all processing chains.
- 9> `EVENT_TYPE_SET_CONVERSATION_DATA`
  - event data comes with the following fields:
    - data: `dict` type; a dictionary of conversation data to be set. This data will be sent back with all future requests.
    - replace: bool; Optional; default: false.
      - When false, the supplied data will be merged into previously set conversation data (if any).
      - When true, the supplied data will replace any existing conversation data.
  - When a chatbot client receives the `EVENT_TYPE_SET_CONVERSATION_DATA` event, it will store the conversation data (either merge into existing data or replace depending on the optional `replace` field) at clientside and always send it back to serverside for future requests.

## Expected Chatbot Client Messaging Support & Use Cases

- `EVENT_TYPE_PARTIAL_MSG` & `EVENT_TYPE_PARTIAL_MSG_FINISH`: 
  - Good for simple stream use cases. i.e. stream the final generation results to users to shorten the waiting time before the first response.
  - A chatbot client should implement the support for this event message type for a better user experience.
  - Our web UI has implemented the support for this event type.
- `EVENT_TYPE_AGENT_STEP` & `EVENT_TYPE_AGENT_STEP_FINISH`:
  - Good for agent-backed chain use cases
  - the data contains all agent decisions & tools for calling & messaging
  - A chatbot client should present this type of data to reveal the agent's decision process and improve the credibility of the answer.
  - Our web UI has implemented the support for this event type.
- `EVENT_TYPE_RUN_LOG` & `EVENT_TYPE_RUN_LOG_FINISH`
  - includes all kinds of information from every part of the chain that happens during the execution
  - Good for debugging/tracking tools which require every detail of the execution.
  - The chatbot client support for this event type is optional.
  - Our web UI has not yet implemented support for this event stream type.
- `EVENT_TYPE_COMPLETE_MSG`
  - Sending one-off complete (non-streaming) messages to users at any time.
  - A chatbot client should implement the support for this event message type.
  - Our web UI has implemented the support for this event type.
- `EVENT_TYPE_ERROR`
  - Notify any possible errors that happened during chain execution
  - A chatbot client should implement the support for this event message type and present the error message properly.
  - Our web UI has implemented the support for this event type.
- `EVENT_TYPE_CLOSE`
  - Indicates the current request processing has been completed and no more events will be sent over. 
  - It's ready for the chatbot client to send a new user inquiry/request.
  - A chatbot client should implement the support for this event message type.
  - Our web UI has implemented the support for this event type.
- `EVENT_TYPE_PING`
  - The requirement of [server-sent-event protocol](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events) to keep the connection open before the processing is fully completed.
  - A chatbot client should implement the support for this event message type.
  - Our web UI has implemented the support for this event type.
- `EVENT_TYPE_SET_CURRENT_ASSISTANT`
  - Allow an assistant chain to express the interest to stay with the user (and processing all future inquiries).
  - A chatbot client might implement the support for this event message type.
  - Our web UI has implemented the support for this event type.
- `EVENT_TYPE_SET_CONVERSATION_DATA`
  - Allow an assistant chain to store conversation data for future reference
  - A chatbot client should implement the support for this event message type.
  - Our web UI has implemented the support for this event type.
