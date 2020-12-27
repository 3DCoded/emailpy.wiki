To send an email, you will first need to create an `EmailManager` (see [here](creating-an-email-manager)) After you have your `EmailManager`, type the following: 
```
message = manager.send(
    "<Email to send to OR List of emails to send to>", 
    subject="<Subject>", # Optional
    body="<Body>", # Optional
    html="<HTML>", # Optional
    attachments="<List of attachments to send>", # Optional
    nofileattach="<List of NoFileAttachments to send ```(see [here](no-file-attachments))```>", # Optional
)
print("Sending...")
while not message.sent:
    pass
print("Sent.")
```

Now you can send emails with this package. 