Store IP-address in a spam-table:

    spammer()
        ->ip('1.2.3.4')
        ->store();


Delete IP-address from a spam-table:

    spammer()
        ->ip('1.2.3.4')
        ->delete();


Restore IP-address from a spam-table:

    spammer()
        ->ip('1.2.3.4')
        ->restore();


Check exists IP-address in a spam-table:

    spammer()
        ->ip('1.2.3.4')
        ->exists();

Set up a schedule to exclude IP addresses that have expired from the spam table. To do this, add the following rules in the `schedule()` method of the `Console/Kernel.php` file:

```php
$schedule->command('spam:scan')
    ->hourly();
```

[To Top](#) | [To Menu](../wiki)