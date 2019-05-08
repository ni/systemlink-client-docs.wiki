<a name='assembly'></a>
# NationalInstruments.SystemLink.Clients.Message

## Contents

- [IEventingMessageSession](#T-NationalInstruments-SystemLink-Clients-Message-IEventingMessageSession 'NationalInstruments.SystemLink.Clients.Message.IEventingMessageSession')
- [IMessageSession](#T-NationalInstruments-SystemLink-Clients-Message-IMessageSession 'NationalInstruments.SystemLink.Clients.Message.IMessageSession')
  - [Close()](#M-NationalInstruments-SystemLink-Clients-Message-IMessageSession-Close 'NationalInstruments.SystemLink.Clients.Message.IMessageSession.Close')
  - [CloseAsync()](#M-NationalInstruments-SystemLink-Clients-Message-IMessageSession-CloseAsync 'NationalInstruments.SystemLink.Clients.Message.IMessageSession.CloseAsync')
  - [Publish(topic,message)](#M-NationalInstruments-SystemLink-Clients-Message-IMessageSession-Publish-System-String,System-String- 'NationalInstruments.SystemLink.Clients.Message.IMessageSession.Publish(System.String,System.String)')
  - [PublishAsync(topic,message)](#M-NationalInstruments-SystemLink-Clients-Message-IMessageSession-PublishAsync-System-String,System-String- 'NationalInstruments.SystemLink.Clients.Message.IMessageSession.PublishAsync(System.String,System.String)')
  - [Subscribe(topic)](#M-NationalInstruments-SystemLink-Clients-Message-IMessageSession-Subscribe-System-String- 'NationalInstruments.SystemLink.Clients.Message.IMessageSession.Subscribe(System.String)')
  - [SubscribeAsync(topic)](#M-NationalInstruments-SystemLink-Clients-Message-IMessageSession-SubscribeAsync-System-String- 'NationalInstruments.SystemLink.Clients.Message.IMessageSession.SubscribeAsync(System.String)')
  - [Unsubscribe(topic)](#M-NationalInstruments-SystemLink-Clients-Message-IMessageSession-Unsubscribe-System-String- 'NationalInstruments.SystemLink.Clients.Message.IMessageSession.Unsubscribe(System.String)')
  - [UnsubscribeAsync(topic)](#M-NationalInstruments-SystemLink-Clients-Message-IMessageSession-UnsubscribeAsync-System-String- 'NationalInstruments.SystemLink.Clients.Message.IMessageSession.UnsubscribeAsync(System.String)')
- [IQueuedMessageSession](#T-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession 'NationalInstruments.SystemLink.Clients.Message.IQueuedMessageSession')
  - [MaxQueueSize](#P-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-MaxQueueSize 'NationalInstruments.SystemLink.Clients.Message.IQueuedMessageSession.MaxQueueSize')
  - [QueueSize](#P-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-QueueSize 'NationalInstruments.SystemLink.Clients.Message.IQueuedMessageSession.QueueSize')
  - [Flush()](#M-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-Flush 'NationalInstruments.SystemLink.Clients.Message.IQueuedMessageSession.Flush')
  - [FlushAsync()](#M-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-FlushAsync 'NationalInstruments.SystemLink.Clients.Message.IQueuedMessageSession.FlushAsync')
  - [GetMaxQueueSizeAsync()](#M-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-GetMaxQueueSizeAsync 'NationalInstruments.SystemLink.Clients.Message.IQueuedMessageSession.GetMaxQueueSizeAsync')
  - [GetQueueSizeAsync()](#M-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-GetQueueSizeAsync 'NationalInstruments.SystemLink.Clients.Message.IQueuedMessageSession.GetQueueSizeAsync')
  - [Read()](#M-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-Read 'NationalInstruments.SystemLink.Clients.Message.IQueuedMessageSession.Read')
  - [Read(timeoutMilliseconds)](#M-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-Read-System-Int32- 'NationalInstruments.SystemLink.Clients.Message.IQueuedMessageSession.Read(System.Int32)')
  - [ReadAsync()](#M-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-ReadAsync 'NationalInstruments.SystemLink.Clients.Message.IQueuedMessageSession.ReadAsync')
  - [ReadAsync(timeoutMilliseconds)](#M-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-ReadAsync-System-Int32- 'NationalInstruments.SystemLink.Clients.Message.IQueuedMessageSession.ReadAsync(System.Int32)')
- [MessageReceivedEventArgs](#T-NationalInstruments-SystemLink-Clients-Message-MessageReceivedEventArgs 'NationalInstruments.SystemLink.Clients.Message.MessageReceivedEventArgs')
  - [#ctor(topic,message)](#M-NationalInstruments-SystemLink-Clients-Message-MessageReceivedEventArgs-#ctor-System-String,System-String- 'NationalInstruments.SystemLink.Clients.Message.MessageReceivedEventArgs.#ctor(System.String,System.String)')
  - [Message](#P-NationalInstruments-SystemLink-Clients-Message-MessageReceivedEventArgs-Message 'NationalInstruments.SystemLink.Clients.Message.MessageReceivedEventArgs.Message')
  - [Topic](#P-NationalInstruments-SystemLink-Clients-Message-MessageReceivedEventArgs-Topic 'NationalInstruments.SystemLink.Clients.Message.MessageReceivedEventArgs.Topic')
- [MessageSession](#T-NationalInstruments-SystemLink-Clients-Message-MessageSession 'NationalInstruments.SystemLink.Clients.Message.MessageSession')
  - [MaxQueueSize](#P-NationalInstruments-SystemLink-Clients-Message-MessageSession-MaxQueueSize 'NationalInstruments.SystemLink.Clients.Message.MessageSession.MaxQueueSize')
  - [QueueSize](#P-NationalInstruments-SystemLink-Clients-Message-MessageSession-QueueSize 'NationalInstruments.SystemLink.Clients.Message.MessageSession.QueueSize')
  - [Close()](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Close 'NationalInstruments.SystemLink.Clients.Message.MessageSession.Close')
  - [CloseAsync()](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-CloseAsync 'NationalInstruments.SystemLink.Clients.Message.MessageSession.CloseAsync')
  - [Dispose()](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Dispose 'NationalInstruments.SystemLink.Clients.Message.MessageSession.Dispose')
  - [Flush()](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Flush 'NationalInstruments.SystemLink.Clients.Message.MessageSession.Flush')
  - [FlushAsync()](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-FlushAsync 'NationalInstruments.SystemLink.Clients.Message.MessageSession.FlushAsync')
  - [GetMaxQueueSizeAsync()](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-GetMaxQueueSizeAsync 'NationalInstruments.SystemLink.Clients.Message.MessageSession.GetMaxQueueSizeAsync')
  - [GetQueueSizeAsync()](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-GetQueueSizeAsync 'NationalInstruments.SystemLink.Clients.Message.MessageSession.GetQueueSizeAsync')
  - [Open()](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Open 'NationalInstruments.SystemLink.Clients.Message.MessageSession.Open')
  - [Open(configuration)](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Open-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration- 'NationalInstruments.SystemLink.Clients.Message.MessageSession.Open(NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration)')
  - [OpenAsync()](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-OpenAsync 'NationalInstruments.SystemLink.Clients.Message.MessageSession.OpenAsync')
  - [OpenAsync(configuration)](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-OpenAsync-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration- 'NationalInstruments.SystemLink.Clients.Message.MessageSession.OpenAsync(NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration)')
  - [Publish(topic,message)](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Publish-System-String,System-String- 'NationalInstruments.SystemLink.Clients.Message.MessageSession.Publish(System.String,System.String)')
  - [PublishAsync(topic,message)](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-PublishAsync-System-String,System-String- 'NationalInstruments.SystemLink.Clients.Message.MessageSession.PublishAsync(System.String,System.String)')
  - [Read()](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Read 'NationalInstruments.SystemLink.Clients.Message.MessageSession.Read')
  - [Read(timeoutMilliseconds)](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Read-System-Int32- 'NationalInstruments.SystemLink.Clients.Message.MessageSession.Read(System.Int32)')
  - [ReadAsync()](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-ReadAsync 'NationalInstruments.SystemLink.Clients.Message.MessageSession.ReadAsync')
  - [ReadAsync(timeoutMilliseconds)](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-ReadAsync-System-Int32- 'NationalInstruments.SystemLink.Clients.Message.MessageSession.ReadAsync(System.Int32)')
  - [Subscribe(topic)](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Subscribe-System-String- 'NationalInstruments.SystemLink.Clients.Message.MessageSession.Subscribe(System.String)')
  - [SubscribeAsync(topic)](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-SubscribeAsync-System-String- 'NationalInstruments.SystemLink.Clients.Message.MessageSession.SubscribeAsync(System.String)')
  - [Unsubscribe(topic)](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Unsubscribe-System-String- 'NationalInstruments.SystemLink.Clients.Message.MessageSession.Unsubscribe(System.String)')
  - [UnsubscribeAsync(topic)](#M-NationalInstruments-SystemLink-Clients-Message-MessageSession-UnsubscribeAsync-System-String- 'NationalInstruments.SystemLink.Clients.Message.MessageSession.UnsubscribeAsync(System.String)')
- [MessageWithTopic](#T-NationalInstruments-SystemLink-Clients-Message-MessageWithTopic 'NationalInstruments.SystemLink.Clients.Message.MessageWithTopic')
  - [#ctor(topic,message)](#M-NationalInstruments-SystemLink-Clients-Message-MessageWithTopic-#ctor-System-String,System-String- 'NationalInstruments.SystemLink.Clients.Message.MessageWithTopic.#ctor(System.String,System.String)')
  - [Message](#P-NationalInstruments-SystemLink-Clients-Message-MessageWithTopic-Message 'NationalInstruments.SystemLink.Clients.Message.MessageWithTopic.Message')
  - [Topic](#P-NationalInstruments-SystemLink-Clients-Message-MessageWithTopic-Topic 'NationalInstruments.SystemLink.Clients.Message.MessageWithTopic.Topic')

<a name='T-NationalInstruments-SystemLink-Clients-Message-IEventingMessageSession'></a>
## IEventingMessageSession `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Message

##### Summary

Represents an open session for sending and receiving messages between
systems connected to the same SystemLink instance. The messages are
received automatically via events.

<a name='T-NationalInstruments-SystemLink-Clients-Message-IMessageSession'></a>
## IMessageSession `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Message

##### Summary

Represents an open session for sending and receiving messages between
systems connected to the same SystemLink instance.

<a name='M-NationalInstruments-SystemLink-Clients-Message-IMessageSession-Close'></a>
### Close() `method`

##### Summary

Closes the message session and releases the client- and server-side
resources associated with the session. Any messages queued for the
session are lost, and any messages pending publication will not be sent.

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-Message-IMessageSession-CloseAsync'></a>
### CloseAsync() `method`

##### Summary

Closes the message session and releases the client- and server-side
resources associated with the session. Any messages queued for the
session are lost, and any messages pending publication will not be sent.

##### Returns

A task representing the asynchronous operation.

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-Message-IMessageSession-Publish-System-String,System-String-'></a>
### Publish(topic,message) `method`

##### Summary

Broadcasts a message to a topic. Subscribers of a topic receive every
message published to the topic.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The topic to publish to. |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The message to publish. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `topic` or `message` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-IMessageSession-PublishAsync-System-String,System-String-'></a>
### PublishAsync(topic,message) `method`

##### Summary

Broadcasts a message to a topic. Subscribers of a topic receive every
message published to the topic.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The topic to publish to. |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The message to publish. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `topic` or `message` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-IMessageSession-Subscribe-System-String-'></a>
### Subscribe(topic) `method`

##### Summary

Subscribes to a topic to receive all messages broadcast with the
specified topic name.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The topic to subscribe to. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `topic` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-IMessageSession-SubscribeAsync-System-String-'></a>
### SubscribeAsync(topic) `method`

##### Summary

Subscribes to a topic to receive all messages broadcast with the
specified topic name.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The topic to subscribe to. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `topic` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-IMessageSession-Unsubscribe-System-String-'></a>
### Unsubscribe(topic) `method`

##### Summary

Unsubscribes from a topic to stop receiving messages for that topic.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The topic to unsubscribe from. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `topic` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-IMessageSession-UnsubscribeAsync-System-String-'></a>
### UnsubscribeAsync(topic) `method`

##### Summary

Unsubscribes from a topic to stop receiving messages for that topic.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The topic to unsubscribe from. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `topic` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='T-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession'></a>
## IQueuedMessageSession `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Message

##### Summary

Represents an open session for sending and receiving messages between
systems connected to the same SystemLink instance. The messages are
received by manually reading from a queue.

<a name='P-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-MaxQueueSize'></a>
### MaxQueueSize `property`

##### Summary

Gets the maximum size (in bytes) of the message queue associated with
this session. This is helpful for determining how much total memory is
available for storing messages.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='P-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-QueueSize'></a>
### QueueSize `property`

##### Summary

Gets the size (in bytes) of the message queue associated with this session.
This is helpful for determining the amount of memory that unread messages
are consuming.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-Flush'></a>
### Flush() `method`

##### Summary

Clears all messages from the session queue without reading them.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-FlushAsync'></a>
### FlushAsync() `method`

##### Summary

Clears all messages from the session queue without reading them.

##### Returns

A task representing the asynchronous operation.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-GetMaxQueueSizeAsync'></a>
### GetMaxQueueSizeAsync() `method`

##### Summary

Gets the maximum size (in bytes) of the message queue associated with
this session. This is helpful for determining how much total memory is
available for storing messages.

##### Returns

A task representing the asynchronous operation.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-GetQueueSizeAsync'></a>
### GetQueueSizeAsync() `method`

##### Summary

Gets the size (in bytes) of the message queue associated with this session.
This is helpful for determining the amount of memory that unread messages
are consuming.

##### Returns

A task representing the asynchronous operation.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-Read'></a>
### Read() `method`

##### Summary

Reads a message from the queue with a default timeout determined by the
server administrator. To read a message, subscribe to a topic first.

##### Returns

The message that was read and information about the topic it was published
to, or null if no messages were available within the timeout period.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-Read-System-Int32-'></a>
### Read(timeoutMilliseconds) `method`

##### Summary

Reads a message from the queue. To read a message, subscribe to a topic first.

##### Returns

The message that was read and information about the topic it was published
to, or null if no messages were available within the timeout period.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| timeoutMilliseconds | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Amount of time, in milliseconds, to keep the
messaging connection open. May be overridden by a maximum value that the server
administrator allows. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-ReadAsync'></a>
### ReadAsync() `method`

##### Summary

Reads a message from the queue with a default timeout determined by the
server administrator. To read a message, subscribe to a topic first.

##### Returns

A task representing the asynchronous operation. When complete, the task
contains the message that was read and information about the topic it was published
to, or null if no messages were available within the timeout period.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession-ReadAsync-System-Int32-'></a>
### ReadAsync(timeoutMilliseconds) `method`

##### Summary

Reads a message from the queue. To read a message, subscribe to a topic first.

##### Returns

A task representing the asynchronous operation. When complete, the task
contains the message that was read and information about the topic it was published
to, or null if no messages were available within the timeout period.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| timeoutMilliseconds | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Amount of time, in milliseconds, to keep the
messaging connection open. May be overridden by a maximum value that the server
administrator allows. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='T-NationalInstruments-SystemLink-Clients-Message-MessageReceivedEventArgs'></a>
## MessageReceivedEventArgs `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Message

##### Summary

Represents event data for receiving a message.

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageReceivedEventArgs-#ctor-System-String,System-String-'></a>
### #ctor(topic,message) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The topic the message was published to. |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The message that was published. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `topic`
or `message` is null. |

<a name='P-NationalInstruments-SystemLink-Clients-Message-MessageReceivedEventArgs-Message'></a>
### Message `property`

##### Summary

Gets the message that was published.

<a name='P-NationalInstruments-SystemLink-Clients-Message-MessageReceivedEventArgs-Topic'></a>
### Topic `property`

##### Summary

Gets the topic the message was published to.

<a name='T-NationalInstruments-SystemLink-Clients-Message-MessageSession'></a>
## MessageSession `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Message

##### Summary

Provides an [IQueuedMessageSession](#T-NationalInstruments-SystemLink-Clients-Message-IQueuedMessageSession 'NationalInstruments.SystemLink.Clients.Message.IQueuedMessageSession') over HTTP or HTTPS
for sending and receiving messages between systems connected to the same
SystemLink instance. The message queue is managed by the web server.
Messages may be dropped if the queue becomes full. The service cleans up
sessions that are not used within a certain period of time.

<a name='P-NationalInstruments-SystemLink-Clients-Message-MessageSession-MaxQueueSize'></a>
### MaxQueueSize `property`

##### Summary

Gets the maximum size (in bytes) of the message queue associated with
this session. This is helpful for determining how much total memory is
available for storing messages.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='P-NationalInstruments-SystemLink-Clients-Message-MessageSession-QueueSize'></a>
### QueueSize `property`

##### Summary

Gets the size (in bytes) of the message queue associated with this session.
This is helpful for determining the amount of memory that unread messages
are consuming.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Close'></a>
### Close() `method`

##### Summary

Closes the message session and releases the client- and server-side
resources associated with the session. Any messages queued for the
session are lost, and any messages pending publication will not be sent.

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-CloseAsync'></a>
### CloseAsync() `method`

##### Summary

Closes the message session and releases the client- and server-side
resources associated with the session. Any messages queued for the
session are lost, and any messages pending publication will not be sent.

##### Returns

A task representing the asynchronous operation.

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Dispose'></a>
### Dispose() `method`

##### Summary

Closes the message session and releases the client- and server-side
resources associated with the session. Any messages queued for the
session are lost, and any messages pending publication will not be sent.

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Flush'></a>
### Flush() `method`

##### Summary

Clears all messages from the session queue without reading them.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-FlushAsync'></a>
### FlushAsync() `method`

##### Summary

Clears all messages from the session queue without reading them.

##### Returns

A task representing the asynchronous operation.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-GetMaxQueueSizeAsync'></a>
### GetMaxQueueSizeAsync() `method`

##### Summary

Gets the maximum size (in bytes) of the message queue associated with
this session. This is helpful for determining how much total memory is
available for storing messages.

##### Returns

A task representing the asynchronous operation.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-GetQueueSizeAsync'></a>
### GetQueueSizeAsync() `method`

##### Summary

Gets the size (in bytes) of the message queue associated with this session.
This is helpful for determining the amount of memory that unread messages
are consuming.

##### Returns

A task representing the asynchronous operation.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Open'></a>
### Open() `method`

##### Summary

Opens a new message session on the web server specified by SystemLink Client.
The system must be either be registered to a SystemLink Server, or it must be a SystemLink server itself.

##### Returns

The opened session.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the current system cannot communicate with a SystemLink Server,
if the configuration provided by SystemLink Client cannot be found,
or if the API call to open a session fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Open-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration-'></a>
### Open(configuration) `method`

##### Summary

Opens a new message session on the web server specified
in `configuration`.

##### Returns

The opened session.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| configuration | [NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration](#T-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration 'NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration') | Defines the web server to connect to and
information about how to connect. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `configuration` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call to open a session fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-OpenAsync'></a>
### OpenAsync() `method`

##### Summary

Asynchronously opens a new message session on the web server specified by SystemLink Client.
The system must be either be registered to a SystemLink Server, or it must be a SystemLink server itself.

##### Returns

The opened session.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the current system cannot communicate with a SystemLink Server,
if the configuration provided by SystemLink Client cannot be found,
or if the API call to open a session fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-OpenAsync-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration-'></a>
### OpenAsync(configuration) `method`

##### Summary

Asynchronously opens a new message session on the web server specified
in `configuration`.

##### Returns

A task representing the asynchronous operation. On successful
completion, contains the opened session.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| configuration | [NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration](#T-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration 'NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration') | Defines the web server to connect to and
information about how to connect. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `configuration` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call to open a session fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Publish-System-String,System-String-'></a>
### Publish(topic,message) `method`

##### Summary

Broadcasts a message to a topic. Subscribers of a topic receive every
message published to the topic.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The topic to publish to. |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The message to publish. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `topic` or `message` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-PublishAsync-System-String,System-String-'></a>
### PublishAsync(topic,message) `method`

##### Summary

Broadcasts a message to a topic. Subscribers of a topic receive every
message published to the topic.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The topic to publish to. |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The message to publish. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `topic` or `message` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Read'></a>
### Read() `method`

##### Summary

Reads a message from the queue with a default timeout determined by the
server administrator. To read a message, subscribe to a topic first.

##### Returns

The message that was read and information about the topic it was published
to, or null if no messages were available within the timeout period.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Read-System-Int32-'></a>
### Read(timeoutMilliseconds) `method`

##### Summary

Reads a message from the queue. To read a message, subscribe to a topic first.

##### Returns

The message that was read and information about the topic it was published
to, or null if no messages were available within the timeout period.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| timeoutMilliseconds | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Amount of time, in milliseconds, to keep the
messaging connection open. May be overridden by a maximum value that the server
administrator allows. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-ReadAsync'></a>
### ReadAsync() `method`

##### Summary

Reads a message from the queue with a default timeout determined by the
server administrator. To read a message, subscribe to a topic first.

##### Returns

A task representing the asynchronous operation. When complete, the task
contains the message that was read and information about the topic it was published
to, or null if no messages were available within the timeout period.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-ReadAsync-System-Int32-'></a>
### ReadAsync(timeoutMilliseconds) `method`

##### Summary

Reads a message from the queue. To read a message, subscribe to a topic first.

##### Returns

A task representing the asynchronous operation. When complete, the task
contains the message that was read and information about the topic it was published
to, or null if no messages were available within the timeout period.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| timeoutMilliseconds | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Amount of time, in milliseconds, to keep the
messaging connection open. May be overridden by a maximum value that the server
administrator allows. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Subscribe-System-String-'></a>
### Subscribe(topic) `method`

##### Summary

Subscribes to a topic to receive all messages broadcast with the
specified topic name.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The topic to subscribe to. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `topic` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-SubscribeAsync-System-String-'></a>
### SubscribeAsync(topic) `method`

##### Summary

Subscribes to a topic to receive all messages broadcast with the
specified topic name.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The topic to subscribe to. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `topic` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-Unsubscribe-System-String-'></a>
### Unsubscribe(topic) `method`

##### Summary

Unsubscribes from a topic to stop receiving messages for that topic.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The topic to unsubscribe from. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `topic` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageSession-UnsubscribeAsync-System-String-'></a>
### UnsubscribeAsync(topic) `method`

##### Summary

Unsubscribes from a topic to stop receiving messages for that topic.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The topic to unsubscribe from. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `topic` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the instance has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='T-NationalInstruments-SystemLink-Clients-Message-MessageWithTopic'></a>
## MessageWithTopic `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Message

##### Summary

Encapsulates a message and the topic it was published to.

<a name='M-NationalInstruments-SystemLink-Clients-Message-MessageWithTopic-#ctor-System-String,System-String-'></a>
### #ctor(topic,message) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topic | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The topic the message was published to. |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The message that was published. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `topic`
or `message` is null. |

<a name='P-NationalInstruments-SystemLink-Clients-Message-MessageWithTopic-Message'></a>
### Message `property`

##### Summary

Gets the message that was published.

<a name='P-NationalInstruments-SystemLink-Clients-Message-MessageWithTopic-Topic'></a>
### Topic `property`

##### Summary

Gets the topic the message was published to.
