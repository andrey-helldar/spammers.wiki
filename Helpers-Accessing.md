To save an IP address with the URL in the database, use the helper `spammer_access()`:

    spammer_access()
        ->ip('1.2.3.4')
        ->url('/foo/bar')
        ->store();

Ban when attempts to get pages with errors exceed a given number.

Example:

* When the number of attempts reaches `100` - ban for `24` hours.
* When the number of attempts reaches `300` - ban for `72` hours.
* When the number of attempts reaches `500` - `permanent ban`.

Default, `permanent ban`.

[To Top](#) | [To Menu](../wiki)