Welcome to the echoCTF.RED wiki!

The following pages include instructions for installing, configuring and running your own self-hosted echoCTF based events.

echoCTF.RED is comprised of a few separate components each of witch requires its own installation and configuration depending on the use case and event type.

These components are are as follows:
* frontend: Interface accessible by all (registered) users
* backend: Interface and console commands accessible only by administrators
* docker masters: Linux (debian) servers running `dockerd`
* docker targets: docker containers running as targets
* gateway server: (optional) If you want to manage and limit access to the targets