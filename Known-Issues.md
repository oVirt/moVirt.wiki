### Known issues:
#### All versions:
* Non-admin users support currently disabled.
* SPICE may not work well with SSL on Android 5.+
* Certificates may not work on Android 4.1 (use "Ignore certificate checking" in advanced connection settings).
* SSLException on Android 4.4 when TLSv1 is dissabled on the engine

#### v2.0.2
* statistics may fail to fetch in oVirt 4.2.+ (see [#301](https://github.com/oVirt/moVirt/issues/301)).

#### v1.6 -v2.0.1
* statistics and dashboard do not work correctly in oVirt 4.2.+

#### v1.7:
* Disks do not work in oVirt 4.0.1 - 4.0.9

#### v0.2 - v1.6:
* Consoles may not work in oVirt 4.0.+

#### v1.3:
* Dashboard and Data Matrix scanner may show incorrect number of vms or wrong vms (i.e. snapshots' vms).

#### v0.2 - v1.2:
* Event triggers may spam you with notifications about old events.
