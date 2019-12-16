#### v2.1:
* Added Shutdown action for graceful shutting down of VMs.
* Renamed stop as Power Off action.

#### v2.0.3:
* bug fixes

#### v2.0.2:
* fixed statistics fetching on vms/hosts

#### v2.0.1:
* fixed few bugs

#### v2.0:
* Added support for multiple oVirt installations and settings
* Actions/lists/dashboards are now filtered by selecting accounts/clusters in the left drawer
* Event lists are now correctly working for single vm, host, etc..
* Better syncing and network detection
* Cleaner ui design and connection settings
* Enhanced security and support for certificates (import from file)
* Sorting and filtering made more usable
* More descriptive errors
* Other small enhancements and bug fixes
* _Breaking Changes_:
  *  old moVirt accounts are incompatible with this release

#### v1.7.1:
* Fixes disk loading in 4.0.z stream of oVirt.

#### v1.7:
* Enhanced dashboard + [documentation](https://github.com/oVirt/moVirt/wiki/User's-guide#dashboard) a  written explaining how the values are actually calculated
* Support for signed certificates for communication with oVirt API (e.g. not self signed ones)
* Support for SPICE + VNC and made SPICE connection more stable
* Many smaller enhancements/fixes

#### v1.6:
* Added full support of v4 API and SSO OAuth2
* Fixes Authenticator and minor bugs
* Removed basic authentication

#### v1.5:
* Added support of the 4.0 engine

#### v1.4:
* Added new dashboard functionality (virtual consumption, clickable cpu/memory consumption)
* Dashboard's statuses now reflect state of vms, hosts, etc. instead of events.
* Better UI (dashboard, adding/editing triggers)
* Better sorting in lists
* Memory units are now displayed correctly

#### v1.3:
* Added support for snapshots
* Enhanced UI (added search button, alignments, colors)
* Disks and Nics are downloaded in the main download loop making them browsable in offline mode
* Minimal Android version moved to 4.1

#### v1.2:
* Added basic support for storage
* Fixes in augmented reality (scan code) part

#### v1.1:
* Added max utilized resources and overview of issues to the dashboard
* Now can survive even completely broken response from the REST API
* Better error handling
* Better UX for the connection settings

#### v0.2:
* Added augmented reality.
* Added icons for events.
* Refresh button on every screen.
* Added connection information icon and notification.
* Added option to set periodic sync with custom time interval.
* Added actions in Host activity (activate, deactivate).
* Added SPICE over SSL support.
* Enriched VM activity with cluster and host information.