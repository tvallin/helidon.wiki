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

* Gracefully close a session: MCP spec does not specify anything for terminating a session.
