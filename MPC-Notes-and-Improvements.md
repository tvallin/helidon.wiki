# Helidon MCP

Implemented features:
  * Tools
  * Prompts
  * Resources
  * Completions

To be implemented:
  * Pagination
  * Progress
  * Logging
  * Sampling
  * Roots
  * Generic notifications listener

## Pagination

Chunk large response into several smaller one linked by a cursor. This is applied to `list` request.

## Progress

Ability for the user to provide a progress token during long running operation. 

## Logging

Send a logging notification to the client

## Sampling

Send a Prompt to the client along with model preferences and system prompt information. 

## Generic notification handler

Client can send notifications. This feature allows user to handle them.

## Additional notes

Work in progress:

* Design weirdness about features and sessions.
* Error propagation and handling in MCP client/server communication. (Some exceptions are thrown and server is hanging, without any information displayed)
* Implement default auto-completion so the user does not have to implement it himself (not required by the spec, can be disabled).
