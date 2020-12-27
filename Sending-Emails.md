To send an email, you will first need to create an `EmailManager` (see [here](creating-an-email-manager)) After you have your `EmailManager`, type the following: 
```
message = manager.send(
    "<Email to send to OR List of emails to send to>", 
    subject="<Subject>", # Optional
    body="<Body>", # Optional
    html="<HTML>", # Optional
    attachments="<List of attachments to send>", # Optional
    nofileattach="<Dictionary of NoFileAttachments to send (see bottom of page)```>", # Optional
)
print("Sending...")
while not message.sent:
    pass
print("Sent.")
```

Now you can send emails with this package. 

NoFileAttachments
NoFileAttachments are files that do not exist, but you still want to send. Your client computer may not have enough memory to send normal attachments, or you want to send files without creating them. This feature does NOT use temporary files and instead sends the files directly without ever creating them. To send a NoFileAttachment: 
```
message = manager.send(
    "<Email to send to OR List of emails to send to>", 
    subject="<Subject>", # Optional
    body="<Body>", # Optional
    html="<HTML>", # Optional
    attachments="<List of attachments to send>", # Optional
    nofileattach={"filename": "file content", "file2": b"Binary file content"}, # Optional
)
print("Sending...")
while not message.sent:
    pass
print("Sent.")