# PayCycle v6

Static offline-capable budget app. Upload these files to the root of a new GitHub repository named `paycycle`, then Settings > Pages > Deploy from a branch > main > / (root) > Save. Open the published HTTPS URL in iPhone Safari, Share > Add to Home Screen > Open as Web App > Add. Open it online once to install offline assets.

**Do not commit budget backups, income figures or expense history.** This public-safe build starts with neutral defaults; import your existing PayCycle JSON backup via the app's Backup menu. Data lives in localStorage on each device. GitHub only hosts code, not data. No automatic synchronization or bank connection is included. Export backups regularly to your private Files/iCloud Drive; importing a backup replaces the entire local budget. Install on the phone first and then import your latest backup into the installed app.

Weekly living expenses and discretionary expenses are recorded separately. Completed tracked weeks release their unspent allowance to surplus or redistribute it proportional to remaining days in the pay cycle. At the end of the cycle any remaining surplus stays in that cycle; it is not automatically added to the next salary. Set the tracking start date to the first segment for which you have all spending records; older segments remain reserved.
