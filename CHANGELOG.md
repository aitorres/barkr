# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/) and this project adheres to [Semantic Versioning](http://semver.org/).

## [0.17.3] - 2026-12-06

### Changed

- Minor optimization on Barkr's `write` logic.
- Minor dependency updates.

## [0.17.2] - 2026-11-22

### Added

- If the Bluesky connection hits rate limits, relevant retry-after information will be logged.

### Changed

- Minor dependency updates.

## [0.17.1] - 2026-11-13

### Changed

- Minimum Python version set to Python 3.11.5
- Support for Python 3.15
- Minor dependency updates

## [0.17.0] - 2026-11-08

### Changed

- **Breaking**: `tweepy` (required for the Twitter connection) is now an optional dependency.
  - By default, a `barkr` installation will not include `tweepy` and Twitter connections will raise an error on runtime.
  - To use Twitter connections, you can now install the `twitter` extra using `barkr[twitter]` which will include the `tweepy` dependency, or manually install `tweepy` yourself.
- Dependency updates.

## [0.16.2] - 2026-10-23

### Changed

- Dependency updates

## [0.16.1] - 2026-10-20

### Changed

- Dependency updates, upgrading is recommended as a mitigation for [the eMudhra security incident](https://discuss.python.org/t/information-for-python-users-regarding-emudhra-emsign-ca-certificate-security-incident/109576).

## [0.16.0] - 2026-09-11

### Changed

- Connection groups: Barkr now rejects duplicate connection names across all groups inside the same `Barkr` instance.
- Discord: improved handling of messages by using direct HTTP calls.
  - The Message Content intent is no longer required for the connection.
- Dependency updates and typing improvements.
  - Updated `atproto` package to the latest version, which includes reduced memory usage when running Bluesky connections.


## [0.15.0] - 2026-06-14

### Added

- Connection groups: you can (optionally) specify a `group` name for each connection. When specified, a connection will only relay messages to other connections in the same group.
  - This is useful to run multiple, independent pipelines (groups) within the a single `Barkr` instance; for example, to sync two separate account pairs without cross-posting between them.
  - The default behaviour (when no groups are specified) is to place all connections in a default group. This ensures backward compatibility with existing setups (`barkr` v0.14.6 and earlier).

### Changed

- Connections (and SDKs) are now lazy-loaded and will only be imported the first time you instantiate a connection of a given type, to reduce initial loading time and memory usage when running a `Barkr` instance scoped to a subset of connections.
- Minor dependency updates.

## [0.14.6] - 2026-06-11

### Fixed

- RSS connection: fixed an issue where the connection would throw an error if it parses a post that does not have a last published date, which is used to set the `min_id` for the connection. We now fallback to the latest published `link` if the published date is not available.

### Changed

- Minor dependency updates and typing tweaks.

## [0.14.5] - 2026-06-04

### Fixed

- Bluesky connection: `_set_min_id_from_user_feed` no longer wipes the existing `min_id` when the author-feed fetch fails or the feed contains only reposts, to reduce possibility of duplicating posts on the next fetch attempt.

### Changed

- Bluesky connection: downgrade the "failed to fetch author feed after N attempts" log from `error` to `warning`, since the failure is transient and recovered automatically on the next polling cycle.
- Unit tests reordering.
- Minor dependency updates.

## [0.14.4] - 2026-05-26

### Changed

- Bluesky connection: network error handlers now gracefully handle generic network errors to account for a broader range of issues.
- Minor refactor to split image and back-off related logic across connections
- Test improvements
- Minor dependency updates

## [0.14.3] - 2026-05-18

### Fixed

- Bluesky connection: fixed an issue where we'd attempt to upload an embed thumbnail with an invalid MIME type, causing the request to be rejected by Bluesky and the post to be published without the embed thumbnail.

### Changed

- Minor dependency updates

## [0.14.2] - 2026-05-11

### Fixed

- Bluesky connection: revert increase on maximum image size (introduced in v0.13.1), as the increase applies only to images uploaded as media attachments and not to embed thumbnails, which are still limited to 1MB by Bluesky.
  - Renamed relevant constants and methods to reflect that the limit is specific to embed thumbnails, to prevent confusion in the future.

## [0.14.1] - 2026-05-11

### Changed

- Minor dependency updates.

## [0.14.0] - 2026-05-11

### Added

- Connection queues and posted message ID collections are now bounded to prevent unlimited memory growth. Default bounds are large enough to not affect deduplication logic, and bounded structures are LRU to keep the most recent messages and connections in memory if the bounds are exceeded.

### Changed

- General refactors to reduce memory usage across the codebase:
  - Reducing memory overhead of all classes and objects by using `__slots__` where possible.
  - Maintaining messages queues in `deque` objects instead of lists, to prevent extra copies of the queues when adding and removing messages.
- Refactored image compression logic on the Bluesky connection with early returns and less memory copies.
- Expanded unit test coverage.
- Removed warnings on test runs.

## [0.13.1] - 2026-05-10

### Added

- Mastodon Activity Bot connection: added support for posting one image to the message, with optional alt text.

### Changed

- Bluesky connection: increased maximum image size to 2MB, after a recent Bluesky appview update.

### Fixed

- Mastodon Activity Bot was incorrectly logging a failure when trying to post a message, even though the message was posted successfully.

## [0.13.0] - 2026-05-04

### Changed

- General improvements on memory usage and performance
  - `Media`, `Message`, `MessageMetadata` objects should use less memory overall
  - Reduced initialization of default metadata objects
  - Improved cleanup of just-sent messages on the writing thread
- Minor dependency updates
- Modernize `pyproject.toml` configuration with `poetry` v2 features
- Updates to Github Actions workflows

## [0.12.0] - 2026-04-14

### Added

- WebhookConnection: added a new connection class to support posting messages to any platform that supports incoming webhooks.
  - This is a write-only connection, with options to set the webhook endpoint and payload key, as well as an optional Bearer token for authentication.

### Changed

- Logging improvements: remove some redundant logs and add context to minimum ID changes on some connections.
- Minor dependency updates

## [0.11.2] - 2026-02-16

### Fixed

- BlueskyConnection: fixed an issue where, if a user's most recent post was a repost, the updated `min_id` could be set incorrectly to the repost's URI, which could be lexicographically less than any of the user's posts, causing the connection to fetch the same posts again on the next read, and cycle through the same posts indefinitely.

## [0.11.1] - 2026-01-24

### Added

- TwitterConnection is now thread-aware for cross-posting threads from other connections

### Changed

- Expanded unit test coverage

## [0.11.0] - 2026-01-24

aka the reply thread update!

### Added

- Initial support for (self-)**thread-aware connections** in Bluesky and Mastodon connections:
  - When reading messages, if a message is a reply to another message, Barkr will record the reply-to relationship between the two messages.
  - When posting messages, if a message is a reply to another message AND the original message was also posted by Barkr to the destination connection, Barkr will set the reply-to relationship on the posted message accordingly
  - This allows Barkr to maintain threads when cross-posting replies between connections that support threading.
  - Replies to messages that were not posted by Barkr, or replies to messages on connections that do not support threading, will continue to be skipped when posting.

### Fixed

- When fetching new posts from a connection, messages are now returned in chronological order (from oldest to newest), and they are processed in this order when posting them on other connections.

### Changed

- Bluesky connection: posts now use the created record URI as an ID, instead of indexation time. Created record URIs are unique and can be sorted chronologically by design.
- Minor dependency updates.
- Minor tweak to Github Actions pipeline.

## [0.10.10] - 2025-12-22

### Fixed

- Bluesky connection now ignores quote posts when fetching new messages, to prevent reposting them across connections without the underlying context.
- Minor fixes on tests.

### Changed

- Add support for Python 3.14, drop support for Python 3.9
- Minor dependency updates.

## [0.10.9] - 2025-10-02

### Changed

- Better logging on errors for the RSS and the Mastodon ActivityBot connections.
- Minor dependency updates

## [0.10.8] - 2025-09-07

### Changed

- Bluesky connection: added exponential back-off logic when fetching new posts, to account for transient network issues.
- Increased unit test coverage
- Minor dependency updates and other refactors

## [0.10.7] - 2025-08-27

### Changed

- Increased timeout for Bluesky-related network requests to 15 seconds, to prevent timeouts on slow connections or when uploading blobs.

## [0.10.6] - 2025-08-05

### Fixed

- Addressed a bug on the Bluesky connection where retrying to post a message after certain kinds of failures would post correctly, but break the rest of the writing thread, preventing further messages from being posted. The root cause is an unbound local variable in the retry logic that was not being assigned correctly.

### Changed

- Minor dependency updates

## [0.10.5] - 2025-08-04

### Added

- Bluesky connection: added support to set who can reply to a post (through thread gates) when posting a message, with the `allowed_replies` parameter.
  - This is an optional parameter, and defaults to `None`, which means that anyone can reply to the post (default behavior before this update).
  - If set, it will be used to set the thread gate for the post, allowing only users who meet the criteria to reply.

### Changed

- Implemented exponential back-off retry logic when retrieving a recently posted message's details on Bluesky.
- Minor dependency updates
- Minor tweaks to error messages and logging statements to support debugging flows.

## [0.10.4] - 2025-07-22

### Changed

- Minor dependency updates

### Fixed

- Catch the right exception on Mastodon connections when there's timeouts and network issues
- Prevent the RSS tests from getting stuck

## [0.10.3] - 2025-06-29

### Changed

- Minor dependency updates
- Minor test coverage updates
- Improved error message on Bluesky errors
- Early return when trying to compress an image that's already within the maximum size allowed by Bluesky, to avoid unnecessary processing.

### Fixed

- Handle invalid MIME types when posting images to Bluesky
- Bluesky connection: handle Bluesky internal server errors gracefully when attempting to upload an embed image for a post.

## [0.10.2] = 2025-05-31

### Added

- Bluesky connection: added a new, optional parameter (off by default) to allow Barkr to compress images that are being posted to Bluesky, if their size exceeds the maximum allowed by the platform.
  - Initially this is only done on embed blobs (e.g. for URL previews), as Barkr doesn't yet support posting images as embeds.
  - This is useful to prevent Bluesky from rejecting images that are too large, and to avoid having to manually resize images before posting them.
  - The default behavior is to not compress images, to keep the current behavior. Images too large will still be rejected by Bluesky, resulting in posts without images.

### Changed

- Minor performance improvements to the Bluesky connection
- Minor dependency updates

## [0.10.1] - 2025-05-21

### Changed

- Minor dependency updates.

### Fixed

- Bluesky connection: fixed an issue where URL facets were not being correctly added to a post with a URL when a request to get embed metadata for the URL failed, even though the facet doesn't need said metadata.

## [0.10.0] - 2025-05-11

aka the media update!

### Added

- Implemented support for storing media (images, videos) in the `Message` model, with descriptive or alt text.
  - Connections can decide whether to support text-only messages or text+media messages.
  - Empty message filter now considers supported message type when deciding if a message is empty (e.g. a message with only media is not empty if the connection supports media).
- Bluesky connection: added support for reading media from messages.
- Mastodon connection: added support for reading media from messages, and adding media to messages.

### Changed

- Minor dependency updates
- Minor tweaks to Github Actions pipeline

## [0.9.8] - 2025-05-06

### Added

- Mastodon connection: added support for reading and writing messages with `visibility` metadata: public, unlisted, private, direct.
  - Note that private and direct messages will not be published to the other connections, to prevent accidental leaks of private messages.

### Changed

- Minor dependency updates
- Minor tweaks to the `Message` model

## [0.9.7] - 2025-04-20

### Added

- Mastodon connection: added support for reading and writing messages with `label` metadata: content warnings, spoiler tags, etc.

### Changed

- Minor dependency updates
- Tweaks to logging statements
- Increased unit test coverage

## [0.9.6] - 2025-04-08

### Fixed

- Bluesky connection: properly handle errors when uploading embed images for posted links.

### Changed

- Minor dependency updates

## [0.9.5] - 2025-04-07

### Added

- More unit test coverage for utility and helper functions.

### Fixed

- Bluesky connection: fixed an issue where the writing thread would stop working after an unhandled timeout exception.

## [0.9.4] - 2025-04-06

### Fixed

- Bluesky connection: fixed an issue where the writing thread would stop working if a message is posted and the details are not retrieved successfully.

## [0.9.3] - 2025-04-03

### Added

- Added support for `language` metadata on the `Message` model, which is currently supported by the Mastodon and Bluesky connections, on read and write operations.

### Changed

- Connections will now raise an error if duplicate modes are being passed on instantiation.
- Minor dependency updates

## [0.9.2] - 2025-03-30

### Fixed

- Twitter connection: fixed an issue retrieving the ID of a posted tweet
- Telegram connection: fixed an issue where the message content was not properly being passed to the bot when sending a message

## [0.9.1] - 2025-03-30

### Fixed

- When posting messages via `Barkr.write_message`, each connection will have its own error-catching logic, so that if one connection fails, the others will still be able to post.

## [0.9.0] - 2025-03-30

### Added

- Implemented a new connection class for ActivityBot, a Mastodon bot implementation, with write support.

### Changed

- Minor dependency updates

## [0.8.11] - 2025-03-22

### Fixed

- Barkr will not attempt to publish a message whose length exceeds a channel's known maximum (Bluesky, Twitter)

### Changed

- Removed unneeded / empty method implementations from non-read/write connections
- Increased test coverage for Mastodon connection
- Minor dependency updates

## [0.8.10] - 2025-03-19

### Fixed

- When posting on Bluesky, an exception trying to retrieve an image thumbnail for a URL embed will no longer cause the whole writing thread to stop working.
- When posting on Bluesky, if the message contains accented characters (e.g. the _é_ in "Andrés") and a URL, the URL facet is now being set to the right substring.

### Changed

- Minor refactors
- Adding small tests for uncovered cases

## [0.8.9] - 2025-03-18

### Fixed

- Bluesky connection can now recover when attempting to post a message with an embed whose preview image is too large

### Changed

- Minor dependency updates
- Increased test coverage for RSS and Telegram connections
- `Message` model can now be imported from `barkr.models` (`barkr.models.message` is still supported to keep backwards compatibility)
- Documented `write_message` method on [`README.md`](./README.md) sample code.

## [0.8.8] - 2025-03-16

### Added

- Add support for embedding URLs (with URL preview and clickable URLs) when creating posts in Bluesky
- Unit tests for MastodonConnection's retry logic

### Changed

- Minor dependency updates

## [0.8.7] - 2025-03-15

### Fixed

- RSS connections will no longer attempt to publish all old entries on connection init.

### Changed

- Minor refactor of the Bluesky connection to handle post embeds.
- Minor dependency updates.

## [0.8.6] - 2025-03-09

### Fixed

- Bluesky posts that contain a single link and multiple words are now being reconstructed successfully.

## [0.8.5] - 2025-03-08

### Fixed

- Connections no longer attempt to publish a post with an empty message
- Bluesky posts that contain a single link (which is trimmed when stored on  `atproto` and stored as an embed) are now being reconstructed successfully.

### Changed

- Minor dependency updates

## [0.8.4] - 2025-03-01

### Fixed

- Gracefully handles server errors when trying to read new messages from connections

### Changed

- Minor dependency updates

## [0.8.3] - 2025-02-25

### Added

- New option on the `Barkr` class to set up a "write rate limit", optional and defaults to `None`. If set, `barkr` will only write the specified amount of messages per each polling period, as a safeguard to prevent publishing too many posts in a limited time.

### Changed

- Minor refactor and more validations added to the `Barkr` class

## [0.8.2] - 2025-02-23

### Added

- New method on the `Barkr` class to enable posting a message to the existing Connections on a non-blocking way, i.e. not requiring the read-write loop to be started.

### Fixed

- Introduce artificial delay after posting on Bluesky to prevent an error when querying for the new post's indexed datetime

### Changed

- Modified minimum supported Python version from 3.9 to 3.9.2

## [0.8.1] - 2025-02-23

### Added

- Support for Python 3.9 and 3.10 (all the way to 3.13)

### Changed

- Minor dependency updates

## [0.8.0] - 2025-02-22

### Added

- Implement an initial, read-only connection class for RSS feeds.

### Changed

- Minor dependency updates

## [0.7.0] - 2025-02-15

### Added

- Implement an initial, write-only connection class for Discord.

### Changed

- All connection classes and enums are now exported from `barkr.connections` in addition to their specific submodules for ease of use (e.g. to use `from barkr.connections import MastodonConnection, DiscordConnection` instead of requiring two different import lines)
- Updated sample code in the [README](./README.md) to showcase all existing connections.

### Fixed

- Minor Python type annotation non-breaking tweaks.

## [0.6.1] - 2025-02-15

### Added

- New Github Actions pipeline to publish new releases directly to PyPI from a clean state, to solve the issue of releases having unneeded, development or test files inside by accident.

### Fixed

- Sample code in the [README](./README.md) file had typos when importing `barkr` modules.

### Changed

- Updated the `mastodon` package to its latest release
- Other minor dependency updates

## [0.6.0] - 2025-02-04

### Added

- Implemented Telegram connection with write support to a chat or channel through a Telegram bot

### Changed

- Minor dependency updates

## [0.5.1] - 2025-01-26

### Changed

- Minor dependency updates

### Fixed

- Fixed an issue in which posted messages were not being tracked successfully on Bluesky, leading to duplicates
- Cleaner filtering of reblogs and replies for Bluesky and Mastodon
- Cleaner logging statements

## [0.5.0] - 2025-01-19

### Added

- Implemented Bluesky connection with read and write support

### Changed

- Minor dependency updates

### Fixed

- Addressed a bug that caused messages to constantly push in a loop due to not keeping track of previously seen messages properly. New unit tests added to prevent this issue from arising again in the future.

## [0.4.0] - 2025-01-11

### Added

- Implemented Twitter connection with support for write-only mode

### Changed

- Dependency updates

## [0.3.0] - 2024-09-25

### Changed

- Dependency updates

### Removed

- Cohost support has been removed since [the platform is now on read-only mode and is being sunsetted](https://cohost.org/staff/post/7611443-cohost-to-shut-down).

## [0.2.1] - 2023-09-27

### Changed

- Test coverage for Cohost Connection increased

## [0.2.0] - 2023-09-26

### Added

- Initial implementation of a Cohost connection. This is the first version to officially support distinct channels!

### Changed

- Test coverage for Mastodon Connection increased

## [0.1.2] - 2023-09-09

### Added

- Library is now marked as a typed package

### Fixed

- Messages retrieved from Mastodon will no longer include HTML tags

## [0.1.1] - 2023-09-09

### Added

- Messages are now wrapped in a custom wrapper class to allow connections to provide with optional metadata

### Fixed

- Connections no longer will attempt to queue / distribute a fetched message that they actually posted before (i.e. only messages posted outside of each connection will be queued)
- Use most recent Mastodon status to retrieve next `min_id`

## [0.1.0] - 2023-09-09

Initial release!

### Added

- Initial implementation of the **Barkr** social media cross-posting tool.
- Implementation of a Mastodon connection
- Basic documentation for the project
