# n8n-zammad-extended

## Shared Drafts

Choose **Shared Draft** in the **Zammad Extended** node. Use an agent API token with update access to the ticket and enable shared drafts for its group.

- **Save Shared Draft** saves the message in the ticket’s **Shared Draft** area. Enter **Ticket ID**, **Message**, and any **Article Fields**. Use **Upload Cache Form ID** for files already staged in Zammad. The output includes `shared_draft_id`.
- **Send Shared Draft** publishes the saved message as a public article on **Ticket ID** and carries over its attachments. Zammad removes the draft as part of the ticket update. The output is the updated ticket.

For an email draft, enter the message in **Message** and set **Type** to **Email** under **Article Fields**. Add **To** and **Subject**. Zammad sends the email through the ticket group’s configured email channel when you run **Send Shared Draft**.

For WhatsApp, choose **WhatsApp** as the article type. Zammad sends it as a reply on the ticket’s existing WhatsApp conversation while the service window is open. [WhatsApp limitations](https://admin-docs.zammad.org/en/latest/channels/whatsapp/limitations.html)

Use **Input Mode → JSON** to supply additional Zammad article fields directly. Workflows using version 1 of the node keep their **New Article (JSON)** parameter.

See the [Zammad Shared Drafts API](https://docs.zammad.org/en/latest/api/ticket/shared_drafts.html).
