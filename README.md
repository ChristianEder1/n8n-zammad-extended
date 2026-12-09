# n8n-zammad-extended

## Shared Drafts

Choose **Shared Draft** in the **Zammad Extended** node. Use an agent API token with update access to the ticket and enable shared drafts for its group.

- **Save Shared Draft** creates or replaces the draft for **Ticket ID**. Enter the article in **Message** and **Article Fields**. Add any pending group, owner, priority, or state changes under **Ticket Changes**. Use **Upload Cache Form ID** for files already staged in Zammad. The output includes `shared_draft_id`.
- **Send Shared Draft** publishes the article currently saved for **Ticket ID**, carries over its attachments, and applies its ticket changes. Zammad removes the draft as part of the ticket update. The output is the updated ticket.

For an email draft, enter the message in **Message** and set **Type** to **Email** under **Article Fields**. Add **To** and **Subject**, and set **Internal** to match the intended visibility in Zammad.

Use **Input Mode → JSON** to supply additional Zammad attributes directly. Workflows using version 1 of the node keep their JSON parameters.

See the [Zammad Shared Drafts API](https://docs.zammad.org/en/latest/api/ticket/shared_drafts.html).
