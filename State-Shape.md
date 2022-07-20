``` javascript

store = {
    session: {},
    servers: {
        serverId: {
            serverData,
            channels:{
                channelId: {
                        channelData,
                        messages: {chat log for message history}
                    }
            },
            images: {normalizedImageData}
        },
        optionalOrderedList: []
    }
    directMessages: {
        recipientId: {
            chatLogs,
            user: {userData of recipient}
        }
    }
}

```