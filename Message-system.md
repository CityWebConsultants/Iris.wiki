<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Programatically reading messages for a user](#programatically-reading-messages-for-a-user)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

The `iris.message` function is used to save a system message for a user ready to be displayed on an Iris site when they next load the page. The messages are made available in every template as `{{iris_messages}}`. Once the message has been displayed to the user, it is deleted.

`iris.message` takes these parameters:

* the **userid** to send the message to
* the **message** content
* the message **type** - a tag that categorises the message

### Programatically reading messages for a user

The `iris.readMessages` function takes a userid and returns the user's available messages. It removes the messages that have been read. This is what the `{{iris_messages}}` variable uses and in most cases, simply using that variable should suffice.