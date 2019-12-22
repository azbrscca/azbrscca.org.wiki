### Password Special Characters
There are some special characters that cause issues in passwords. I have not determined the character set that causes a problem, but when it occurs, the impacted user cannot log into the site. Someone with direct access to the database needs to manually change the user’s password by updating their record in the ax_entrants table.

Find the user in the `ax_entrants` table by name, email, etc. You will need the user's `id`
Example:
```
SELECT * FROM `ax_entrants` WHERE `name_first` LIKE 'Jeff' AND `name_last` LIKE 'Israel'
```
(1 result from that query, id is `1`)

Update the user's password using their id.
```
UPDATE `ax_entrants` SET `password` = SHA1('new password') WHERE `ax_entrants`.`id` = 1;
```

From there, provide the new password to the user via email with the direction to change it when they log in again.

### Auto Assignment Failure

Occasionally (maybe 2-4 times in the last five years?) the auto-assignment of run groups has malfunctioned in a way that I have never been able to duplicate. The system is still usable, but this causes a higher number of conflicts and significantly more work in manually assigning run groups and positions. The corrective action is that registration has to be reset, meaning direct database access to clear out the run group and position assignments.

The way to resolve this is to wipe out the entry forms for the event. When the auto-assignment runs, it takes information from the `ax_registration` and other tables and creates entries in the `ax_entry_forms` table.

```
DELETE FROM `ax_entry_forms` WHERE `ax_entry_forms`.`event_id` = `<id>`;
```

It is strongly recommended that to use PhpMyAdmins _Simulate Query_ function before executing this query. Compare the number of affected rows the simulation yields to the number of registrations for the event.

To find an event's id, query the `ax_events` table by `date` and `organization_id`. Values for `organization_id` can be found by inspecting the `ax_organizations` table. Alternatively, join tables in the query with something like this:

```
SELECT `ax_events`.`id`, `ax_events`.`date`, `ax_organizations`.`shortname` FROM `ax_events` JOIN `ax_organizations` on `ax_organizations`.`id` = `ax_events`.`organization_id` WHERE `ax_organizations`.`shortname` = 'AZBR' and `ax_events`.`date` = '2019-12-08';
```

The result of the above query yields:

| id | date | shortname |
|---|---|---
| 422 | 2019-12-08 | AZBR |

Thus, to remove all the entry forms for AZBR's December 8, 2019 event, use the id `422`.

### SCCA Membership Verification

SCCA provides a web service that allows verification of memberships via an authenticated request. They also whitelist IP addresses to use the service. The wrapper to this service in the registration site fails "open" and does not prevent an entrant from registering for an event if their membership has expired, is canceled, or the SCCA service cannot be reached to verify it.

**TODO**: find and provide contact info for updating this to a new IP address so the 