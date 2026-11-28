# Salinka ERP workspace

The Next.js app is in [`salinka-erp`](./salinka-erp). Its only initial owner is Samih.

From this workspace folder, start it with:

```powershell
npm.cmd run dev
```

In PowerShell, use `npm.cmd` if the `npm` command is blocked by the local script execution policy. From Command Prompt or another shell, `npm run dev` works as usual.

To run database commands from this folder, use `npm.cmd run db:generate`, `npm.cmd run db:migrate`, and `npm.cmd run db:seed`.

The Trips register records client consignments, active trucks and drivers, cargo details, delivery status, and transport charges. After configuring `DATABASE_URL`, apply the trip migration with `npm.cmd run db:migrate`.

Petty Cash lets you write expenses directly and has an Invoices subtab for expenses recorded with a supplier invoice number. Apply its database migration with `npm.cmd run db:migrate` after configuring `DATABASE_URL`.
