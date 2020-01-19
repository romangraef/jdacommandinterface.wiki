The pagination package provides messages with reaction buttons, as well as the specific case of reaction buttons for flipping through a collection of messages.

## Normal message with buttons.
Use `ReactableMessage#watch(Context, Message)` to watch on an existing message. This returns a `ReactableMessage` instance, on which you can add buttons using `ReactableMessage#on(Emote/String, Consumer<MessageReactionAddEvent>)`. Those handlers will be executed when a user reacts to that emoji. That emoji is also added to the message by the bot.
<!-- language-all: java -->

```java
Message mes = context.send("> haha click buttons").complete();
ReactableMessage.watch(context, mes)
    .on("\uD83D\uDC9C", ev -> context.send("You clicked the heart").queue());
```

Just remember that there is an upper limit to the amount of emojis you can add to a message.

## Pagination
Pagination is a bit more complicated. You can't work with already existing message and instead, will have to use `PaginatedMessage#sendPaginatedMessage(Context, PageSupplier, MessageFormatter)`. The context will determine in which channel the message will be sent. The `PageSupplier` is an interface, which provides the actual pages. There is a default implementation, the ArrayPageSupplier, which accepts an array. The PageSupplier doesn't have to supply `String`s, but can work with other stuff too. The job of the `MessageFormatter` is it to transform the supplied value into a message. There is a default implementation for `String`s (`RawMessageFormatter.INSTANCE`).

```java
PaginatedMessage.sendPaginatedMessage(context, new ArrayPageSupplier("A", "b", "c"), RawMessageFormatter.INSTANCE);
```