In order to post content to BioAcoustica, or to annotate recordings (whether using R or manually) you will need to [register](http://bio.acousti.ca/user) for an account.

NB: Please contact a BioAcoustica administrator before giving bots free reign to upload content and annotations.

## Logging in via R
> c <- bioacoustica.authenticate("username", "password")

This will return a logged in connection (CURLHandle), c, to the BioAcoustica website. This connection may then be passed to other functions that require authentication. For example, to post a new annotation to BioAcoustica using the connection, c:
> bioacoustica.postAnnotation("/path/to/recording", "Call", "Heteropteryx dilatata", 0, 1, c)