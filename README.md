# StockFlow

## CS 360 Module Eight Portfolio Reflection

### App Requirements and Goals

StockFlow is an Android inventory management app designed for individuals and small businesses that need to track supplies. Users can create an account, sign in, add or delete inventory items, adjust quantities, and search their inventory. The dashboard shows the **total number of units** and **how many items are out of stock**. Users can also opt in to an SMS notification when an item's quantity reaches zero.

### User-Centered Design

I designed the app around three main tasks:

- **Sign in** to access an account's inventory.
- **Check inventory** from a dashboard with search, stock totals, and quantity controls.
- **Add an item** on a dedicated screen.

Putting quantity controls next to each item lets users update stock without leaving the list. Keeping item entry on its own screen makes the dashboard easier to scan. I also kept SMS optional so users can manage inventory without granting SMS permission.

### Coding Approach

I used my Project Two layouts as the starting point for Project Three and built the functionality in stages. I prefer editing XML directly because I can see how the layout, view IDs, and shared resources are defined. As the dashboard evolved, I replaced the static cards with a `RecyclerView` so the list could display the items stored in the database.

I would use the same approach in future projects by building one complete workflow at a time, from the user's action to the saved data and the updated screen.

### Testing

I tested features as I added them by signing in, adding and deleting items, and adjusting quantities to see whether the dashboard reflected those changes. For SMS, I ran StockFlow on the **Pixel 10 emulator** and used the **Pixel 7 emulator** to receive the message. That let me verify the result from the recipient's side. Testing as I went helped me narrow down which feature to investigate when something behaved differently than I expected.

### Overcoming a Challenge

One challenge was adding text notifications while keeping SMS permission optional. I tied the notification to a specific inventory event: an item reaching zero. Users can choose whether to enable alerts, and the quantity update still works if alerts are off or permission is unavailable.

### Strongest Component

I'm most proud of the **inventory dashboard**. It brings together the database, a dynamic item list, search, quantity controls, and stock totals in one screen. It shows how I connected the Android UI to stored data while keeping the interaction straightforward. A user can find an item, change its quantity, and see the effect on the inventory summary without navigating away.
