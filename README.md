# SmartSpend

SmartSpend is a personal finance and expense-tracking web application built with **React, Vite, Firebase Authentication, and Cloud Firestore**. It helps users organize monthly income, allocate budgets to expense categories, record spending, review transaction history, and understand their budget health.

The application uses a clean, light fintech interface with an emerald-green visual theme.

## Features

### 1. Authentication
- Create an account using an email address and password.
- Sign in using email and password.
- Continue with Google.
- Request a password-reset email.
- Sign out of the application.
- Mobile devices use the Google sign-in redirect flow.

### 2. Dashboard
- View total monthly income, spending, and remaining balance.
- See an overview of budget utilization.
- Review expense categories.
- View recent transactions.
- Navigate to budget and transaction details.

### 3. Budget and category management
- Create expense categories with a name, monthly budget, icon, and optional description.
- Edit existing categories.
- Delete categories.
- View allocated, spent, and remaining amounts for each category.
- Validate category budgets against the configured monthly income.

### 4. Expense tracking
- Record an expense from a category's detail page.
- Enter an amount using the spending slider.
- Add an optional expense description.
- Review the amount remaining before confirming a withdrawal.
- Update the category's spent amount and add a transaction record after confirmation.

### 5. Category details and history
- View the category's total allocation.
- See the amount used and remaining balance.
- Review budget utilization.
- View transactions associated with the selected category.
- Switch the history view between all records and the current month.

### 6. Transactions
- View recorded transactions.
- Search transactions by category name or description.
- See transaction count, total spending, and average transaction amount.
- Export the displayed search results to a CSV file.

### 7. Analytics
- Review total spending.
- See a daily-average spending figure.
- View the calculated savings rate.
- Compare spending across expense categories.
- Review spent-versus-remaining budget information.

### 8. Settings
- View the authenticated user's profile name and email address.
- Set or update monthly income.
- See the total amount allocated across expense categories.

### 9. Daily receipts interface
- View the daily email receipt settings screen.
- Toggle the daily receipt and no-expense-day preferences in the interface.
- See the account email address and delivery-status information.

**Important:** Scheduled daily email delivery is not implemented in this version. The receipts page is currently a UI preview; it requires a deployed Firebase Cloud Function and a configured server-side email provider before actual scheduled emails can be sent. The toggles currently manage local page state and are not persisted as receipt preferences.

### 10. Help centre
- Open the help centre from the application sidebar.
- Submit a support message with name, email, and message.
- The form submits to the Formspree endpoint configured in `src/components/modals/HelpModal.jsx`.

The Formspree form must be active and configured to receive submissions.

### 11. Data persistence and access control
- Firebase Authentication identifies each user.
- Cloud Firestore stores user profile information, categories, and transactions.
- User records are organized under the authenticated user's UID.
- Firestore rules restrict access to a user's own documents.
- The application loads existing records when the user signs in.
- Changes are synchronized to Firestore after a short debounce.
- New accounts are not populated with demo categories or transactions.

## Technology stack

| Area | Technology |
|---|---|
| Frontend framework | React 18 |
| Build tool and development server | Vite 6 |
| Language | JavaScript (ES modules) |
| Styling | CSS, Tailwind CSS 3 |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| Routing | React Router DOM 6 |
| Icons | Lucide React |
| Charts and visualization dependency | Recharts |
| Support form integration | Formspree |

## Project structure

```text
SmartSpend-main/
├── public/                       # Static public assets (if added)
├── src/
│   ├── components/
│   │   ├── common/
│   │   │   └── Shared.jsx        # Shared UI components
│   │   └── modals/
│   │       ├── CategoryModal.jsx # Add/edit/delete category modal
│   │       └── HelpModal.jsx     # Support form modal
│   ├── data/
│   │   └── categories.js         # Empty initial category/transaction data
│   ├── pages/
│   │   ├── Analytics.jsx
│   │   ├── Budgets.jsx
│   │   ├── CategoryDetails.jsx
│   │   ├── Dashboard.jsx
│   │   ├── Login.jsx
│   │   ├── Receipts.jsx
│   │   ├── SettingsPage.jsx
│   │   └── Transactions.jsx
│   ├── services/
│   │   ├── categoryService.js    # Category ID and validation helpers
│   │   └── firestoreService.js   # Firestore load and save operations
│   ├── utils/
│   │   └── currency.js           # INR currency formatting
│   ├── App.jsx                   # App shell, routes, auth and shared state
│   ├── firebase.js               # Firebase initialization
│   ├── index.css                 # Application styles
│   └── main.jsx                  # React entry point
├── .env.example                  # Firebase environment variable template
├── .gitignore
├── firebase.json
├── firestore.rules               # Firestore access rules
├── index.html
├── package.json
├── package-lock.json
├── postcss.config.js
├── tailwind.config.js
├── vite.config.js
└── README.md
```

## Getting started

### Prerequisites

- Node.js (LTS recommended)
- npm
- A Firebase project
- A modern web browser

### 1. Download or clone the project

```bash
git clone <YOUR_REPOSITORY_URL>
cd SmartSpend-main
```

If you downloaded the ZIP file, extract it and open the `SmartSpend-main` directory in your terminal.

### 2. Install dependencies

```bash
npm install
```

### 3. Configure Firebase

Create a Firebase project in the [Firebase Console](https://console.firebase.google.com/).

Register a Web App in your Firebase project and copy its Firebase configuration values.

Create a `.env` file in the project root. You can use `.env.example` as a template:

```env
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_APP_ID=your_firebase_app_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
```

Replace the example values with the configuration from your Firebase Web App.

The application reads these variables in `src/firebase.js`.

### 4. Enable Firebase Authentication

In the Firebase Console:

1. Open **Authentication**.
2. Open **Sign-in method**.
3. Enable **Email/Password**.
4. Enable **Google** if you want Google sign-in.
5. Configure the authorized domains for your development and deployed application.

### 5. Configure Cloud Firestore

1. Open **Firestore Database** in the Firebase Console.
2. Create a Firestore database.
3. Publish the rules from `firestore.rules`.

The rules allow an authenticated user to read and write only the documents stored under their own UID.

Do not deploy permissive test rules to production.

### 6. Start the development server

```bash
npm run dev
```

Vite will print the local development URL in the terminal (normally `http://localhost:5173`).

### 7. Create a production build

```bash
npm run build
```

### 8. Preview the production build locally

```bash
npm run preview
```

## Available npm scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the Vite development server |
| `npm run build` | Builds the application for production |
| `npm run preview` | Serves the production build locally for preview |

## Firestore data organization

The application stores user data using a UID-based structure:

```text
users/
└── {userId}/
    ├── profile fields
    ├── categories/
    │   └── {categoryId}
    └── transactions/
        └── {transactionId}
```

The user document stores profile information and monthly salary. Categories and transactions are stored in their respective subcollections.

The current Firestore service loads the profile, categories, and transactions when a user signs in. It synchronizes the current categories, transactions, and salary when application state changes.

## Application routes

| Route | Page |
|---|---|
| `/` | Dashboard |
| `/budgets` | Budget categories |
| `/category/:id` | Selected category details |
| `/transactions` | Transaction history |
| `/analytics` | Spending analytics |
| `/receipts` | Daily receipts settings preview |
| `/settings` | Profile and monthly income settings |
| `/login` | Redirects to the main application route; unauthenticated users see the login screen |

## Currency

SmartSpend formats monetary values in Indian Rupees (INR) using the `Intl.NumberFormat` API and the `en-IN` locale.

## Current implementation notes and limitations

The following points describe the code in this project archive and should be considered before presenting the application as production-ready:

- **Daily email scheduling:** The receipts screen is a preview only. No scheduled Cloud Function or server-side email delivery implementation is included.
- **Receipt preferences:** The receipt toggles are local component state; they are not saved to Firestore.
- **Transaction date-range filter:** The Transactions page displays an all-time/this-month/last-month selector, but the current transaction list filtering is based on the search text. The date-range selection is not yet connected to filtering logic.
- **Analytics period:** The analytics page currently displays a fixed month label and uses the data already loaded into application state; it does not provide a fully implemented month selector.
- **Dashboard search and notification controls:** These are interface elements; the search field does not currently implement global search, and the notification control displays a simple acknowledgement.
- **Profile editing:** The profile name is managed through Firebase Authentication; the Settings page currently displays the profile information rather than providing a full profile-edit workflow.
- **Data synchronization:** The app saves the current category and transaction collections as a batch after a debounce. Review this strategy and Firestore batch limits if the application is expanded to support large transaction histories.
- **No demo records:** New accounts start empty. Users need to configure monthly income and create their own categories and transactions.

## Security and configuration

- Do not commit `.env` files or expose private credentials.
- Keep `.env.example` limited to placeholder values.
- Deploy the Firestore security rules before using the application with real accounts.
- Configure Firebase Authentication authorized domains for every deployed domain.
- Keep privileged operations and email-provider credentials on a trusted server environment; never place server secrets in Vite client-side environment variables.
- Review Firebase usage, access rules, and billing limits before production deployment.

## Future improvements

Potential enhancements for a future release include:

- Implement scheduled daily expense emails using Firebase Cloud Functions and a server-side email provider.
- Persist receipt preferences in Firestore.
- Implement transaction date filtering and pagination.
- Add month/year selection to analytics.
- Add transaction editing and deletion.
- Add budgets and spending trends across multiple months.
- Add tests for authentication, budget validation, expense recording, and Firestore operations.
- Add stronger loading, offline, and synchronization feedback.

## License

No license file was present in the inspected project archive. Add a `LICENSE` file if you intend to distribute the project under a specific open-source license.
