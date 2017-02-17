### Analyzers
- [What version of MaxMind TheHive uses?](https://github.com/CERT-BDF/Cortex/wiki/FAQ#what-version-of-maxmind-thehive-uses)
- [How often are the MaxMind databases refreshed?](https://github.com/CERT-BDF/Cortex/wiki/FAQ#how-often-are-the-databases-refreshed)
- [How shall I configure the MaxMind analyzer?](https://github.com/CERT-BDF/Cortex/wiki/FAQ#https://github.com/CERT-BDF/TheHive/wiki/FAQ#how-often-are-the-maxmind-databases-refreshed)
- [Can I use the commercial versions of the databases?](https://github.com/CERT-BDF/Cortex/wiki/FAQ#can-i-use-the-commercial-versions-of-the-databases)

## MaxMind
### What version of MaxMind Cortex uses?
The MaxMind analyzer includes the GeoLite2 free City and Country databases.

### How often are the MaxMind databases refreshed?
Cortex does not refresh those databases. It is up to you to create a cron job to refresh them at the frequency you want. The files to update are:
- `analyzers/MaxMind/GeoLite2-City.mmdb`
- `analyzers/MaxMind/GeoLite2-Country.mmdb`

You can fetch up-to-date versions from <https://dev.maxmind.com/geoip/geoip2/geolite2/>.

### How shall I configure the MaxMind analyzer?
No configuration is required. If it looks like the analyzer is not working, please clear the cache of your browser and retry. If it still doesn't work, please join [TheHive User Discussion Forum](https://groups.google.com/a/thehive-project.org/d/forum/users) or [open an issue on GitHub](https://github.com/CERT-BDF/Cortex-analyzers/issues/new).

### Can I use the commercial versions of the databases?
The current version of Cortex does not offer that possibility. If you'd like to have it, please [request it]((https://github.com/CERT-BDF/Cortex-analyzers/issues/new).

### Misc
