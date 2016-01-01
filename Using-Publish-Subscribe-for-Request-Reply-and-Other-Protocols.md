# Using Publish-Subscribe for Request-Reply and Other Protocols

This document suggests a scheme for implementing several _scalability protocols_ using a publish-subscribe protocol. This can be used, for example, to implement a request-reply protocol over MQTT.

This document is inspired by the "Scalability Protocols" defined by [nanomsg](http://nanomsg.org/v0.8/nanomsg.7.html) and is based on Eclipse Kura's [MQTT Namespace Guidelines](http://eclipse.github.io/kura/ref/mqtt-namespace.html).

`nanomsg` defines several _Scalability Protocols_ (in addition to _publish-subscribe_):

- one-to-one (pair)
- request-reply
- survey
- pipeline
- bus

This document does not discuss the _bus_ protocol since it is not scalable beyond a limited number of participants.

## One-to-One

Each party:

 - subscribe to `{self}`
 - publish to `{other}`

## Request-Reply

Summarised from: [MQTT Namespace Guidelines](http://eclipse.github.io/kura/ref/mqtt-namespace.html)

`server` is short for anything that identifies the party that waits for requests, e.g. `{account-id}/{client-id}/{application-id}/` or `{serial-number}/`, etc.

Initializing `server`:

 - subscribe to `{server}` topic

Sending request (from `client` to `server`):

 - generate a unique `request-id`
 - subscribe to `{server}/replies/{request-id}`
 - publish request to `{server}` (payload includes `request-id`)
 - after reply or timeout, unsubscribe from `{server}/replies/{request-id}`

Sending reply (from `server` to `client`):

 - extract `request-id` from payload
 - publish reply to `{server}/replies/{request-id}`

## Survey

> Allows to broadcast a survey to multiple locations and gather the responses. ([nanomsg](http://nanomsg.org/v0.8/nn_survey.7.html))

Initializing respondents:

 - subscribe to `surveys`

Surveyor:

 - generate a unique `survey-id`
 - subscribe to `surveys/{survey-id}`
 - publish question and deadline to `surveys` (payload includes `survey-id`)
 - after deadline, unsubscribe from `surveys/{survey-id}`

Respondent:

 - extract `survey-id` from payload
 - if deadline did not pass, publish answer to `surveys/{survey-id}`

## Pipeline

TBD?
