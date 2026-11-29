# Actors

[Wiki home](https://github.com/damiano-cacchiarelli/torrent-web-manager/wiki/Home) · [Features](https://github.com/damiano-cacchiarelli/torrent-web-manager/wiki/Features) · [Use cases](https://github.com/damiano-cacchiarelli/torrent-web-manager/wiki/Use-cases)

One person can act as both a user and an administrator. qBittorrent is the external system that executes torrent operations.

## A-01 User

Uses the dashboard to manage torrents and keep track of media tasks. The user chooses which torrents to add, which files or folders to rename, and when to reuse or recheck existing data.

Related use cases include [browsing torrents](https://github.com/damiano-cacchiarelli/torrent-web-manager/wiki/Use-cases#uc-02-browse-torrents), [adding a torrent](https://github.com/damiano-cacchiarelli/torrent-web-manager/wiki/Use-cases#uc-03-add-a-torrent), [renaming files or folders](https://github.com/damiano-cacchiarelli/torrent-web-manager/wiki/Use-cases#uc-04-rename-a-file-or-folder), [reusing data for seeding](https://github.com/damiano-cacchiarelli/torrent-web-manager/wiki/Use-cases#uc-05-reuse-existing-data-for-seeding), [forcing a recheck](https://github.com/damiano-cacchiarelli/torrent-web-manager/wiki/Use-cases#uc-06-force-a-recheck), and [managing media tasks](https://github.com/damiano-cacchiarelli/torrent-web-manager/wiki/Use-cases#uc-07-manage-a-media-task).

## A-02 Administrator

Runs Torrent Web Manager, configures its connection to qBittorrent, and resolves connectivity or authentication failures. [UC-01 Connect to qBittorrent](https://github.com/damiano-cacchiarelli/torrent-web-manager/wiki/Use-cases#uc-01-connect-to-qbittorrent)

## A-03 qBittorrent

Provides torrent and file information through its Web API and executes requests to add torrents, rename content, and check data. It controls seeding according to the torrent's state and the client's settings.

qBittorrent supports [connecting](https://github.com/damiano-cacchiarelli/torrent-web-manager/wiki/Use-cases#uc-01-connect-to-qbittorrent), [browsing](https://github.com/damiano-cacchiarelli/torrent-web-manager/wiki/Use-cases#uc-02-browse-torrents), [adding](https://github.com/damiano-cacchiarelli/torrent-web-manager/wiki/Use-cases#uc-03-add-a-torrent), [renaming](https://github.com/damiano-cacchiarelli/torrent-web-manager/wiki/Use-cases#uc-04-rename-a-file-or-folder), [reseeding](https://github.com/damiano-cacchiarelli/torrent-web-manager/wiki/Use-cases#uc-05-reuse-existing-data-for-seeding), and [rechecking](https://github.com/damiano-cacchiarelli/torrent-web-manager/wiki/Use-cases#uc-06-force-a-recheck).
