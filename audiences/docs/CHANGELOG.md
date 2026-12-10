# Version 3.3.1 (2026-12-10)

**Improvements:**
- Add the Fort Myers (`FTM`) and Charleston (`CHS`) territory abbreviations to the default `territory_abbreviations`. Also released for 3.2.x as 3.2.3.

# Version 3.3.0 (2026-11-13)

**Breaking Changes:**
- Rename `Audiences.config.read_source` to `Audiences.config.source`, the `Audiences.read_source` accessor to `Audiences.source`, and `Audiences::ReadSources::Legacy` to `Audiences::Sources::Legacy`. There is no alias for the old names.
- Audience calculation, the context endpoints, and the `has_audience` readers now go through `Audiences.source`, not only `GET /scim(/*scim_path)`. A custom adapter has to implement `groups_of`, `users_matching`, `all_users`, `extra_users_of`, `find_users`, `present`, `search_users`, and `identity_keys` as well as `fetch`. `find_users(references)` looks users up by `id` and/or `externalId`; `Sources::Legacy` returns `ExternalUser.from_scim(*references)`.
- `Context#users` returns the adapter's own records, and Audiences promises no attributes on them (for example, no `user_id`). With the default `Legacy` adapter nothing changes. To get identity keys with any adapter, call `Audiences.source.identity_keys(context.users)`.
- Remove `ExternalUser.matching` and `ExternalUser.matching_any`. Their behavior moved into `Sources::Legacy#users_matching(groups:)` and `Context`.
- `Context#extra_users` is now an explicit reader that goes through `Audiences.source`. The association behind it is renamed `legacy_extra_users`; the `extra_users=` writer keeps its name.

**Improvements:**
- Add the nullable string columns `audiences_criterion_groups.source_group_id` and `audiences_context_extra_users.source_user_id`, each with an index. The legacy foreign keys are still written on every save, next to the new columns. The migrations leave existing rows with `NULL` source IDs. Before enabling the replacement adapter for audience calculation, the host application must populate these columns on existing join rows and verify that the IDs resolve to the intended groups and users.
- `UsersSearch#as_json` renders through `Audiences.source.present`.
- `UsersSearch.new(query:)` without a `scope:` searches `Audiences.source.all_users` instead of `ExternalUser`.
- Document the port, the stored references, the scope requirements, and the identity-key rule in the README.

**Development:**
- Add `db-query-matchers` as a development dependency.

# Version 3.2.2 (2026-11-04)

**Bug Fixes:**
- Fix a race where a criterion could match every user when a concurrent context update replaced the criteria while the audience was being resolved. `ExternalUser.matching` now loads a criterion's groups once, so a criterion with no groups always matches no one.

# Version 3.2.1 (2026-10-22)

**Compatibility:**
- Restore Rails 7.1 support so applications can adopt the pluggable read source while transitioning to Rails 7.2. Audiences development remains on Rails 8.1, and Rails 7.1 is covered by the compatibility test matrix.

# Version 3.2.0 (2026-10-21)

**Breaking Changes:**
- Require Rails 7.2 or newer and Ruby 3.1 or newer. Rails 6.1, 7.0, and 7.1 are no longer supported. [#567](https://github.com/powerhome/audiences/pull/567)

**Improvements:**
- Add `Audiences.config.read_source` and the `Audiences.read_source` accessor so applications can supply a custom source for `GET /scim(/*scim_path)` through a `fetch(resource_type:, query:, start_index:, count:)` interface. [#565](https://github.com/powerhome/audiences/pull/565)
- Default to `Audiences::ReadSources::Legacy`, preserving local user/group reads, configured scopes, search, pagination, and JSON serialization. Context endpoints and audience calculations continue to use the local projection.
- Document read-source configuration, reload-safe initialization, the request/response contract, and scope requirements.

**Development:**
- Update the development bundle to Rails 8.1 and cover Rails 7.2, 8.0, and 8.1 with both MySQL and PostgreSQL in CI. Refresh development and appraisal dependencies. [#567](https://github.com/powerhome/audiences/pull/567)

# Version 3.1.0 (2026-09-23)

**Development:**
- Update the dummy application's Playbook UI dependency from a prerelease to the released 16.11.0 version. [#562](https://github.com/powerhome/audiences/pull/562)

# Version 3.0.0 (2026-06-18)

**Breaking Changes:**
- Removed TwoPercent gem dependency from Gemfile - tests now use internal TestDomainEvents module

**Improvements:**
- Refactored all integration observers (UpsertUsers, DeleteUsers, UpsertGroups, DeleteGroups) to use shared block-based log_sync_operation method in ObserverBase for cleaner, more maintainable code
- Added Ruby 3.4 compatibility via drb gem dependency
- Fixed Rubocop violations in all observers by extracting helper methods

**Code Cleanup:**
- Removed PersistedResourceEvent and ApplicationEvent classes (dead code from old SCIM architecture)
- Removed lib/audiences/scim/ directory containing deprecated SCIM observers (replaced by Integrations observers in v2.0)

# Version 2.0.2 (2026-06-11)

- Update territory name from "Raleigh" to "Raleigh-Durham"

# Version 2.0.1 (2026-05-08)

- Fixes a performance issue where we load all users when updating memberships [#557](https://github.com/powerhome/audiences/pull/557)

# Version 2.0 (2025-08-25)

The all new 2.0 release inverts the SCIM logic, where now Audiences no longer pulls data from SCIM, but rather it will receive and cache SCIM data, allowing for an in database calculation of audiences. This improved process allows audiences to be more independent from SCIM, while still compatible with the protocol.

- Update ExternalUser on membership changeas [#541](https://github.com/powerhome/audiences/pull/541)
- Filter extra_users in context JSON [#540](https://github.com/powerhome/audiences/pull/540)
- Introduce helpful scopes [#538](https://github.com/powerhome/audiences/pull/538)
- Allow inactive groups in criteria [#537](https://github.com/powerhome/audiences/pull/537)
- Allow creating external users and groups with internal and external ids [#536](https://github.com/powerhome/audiences/pull/536)
- Reactive audience recalculation [#535](https://github.com/powerhome/audiences/pull/535)
- match group criteria [#534](https://github.com/powerhome/audiences/pull/534)
- Configurable default user and groups scope [#533](https://github.com/powerhome/audiences/pull/533)
- Default authentication to reject requests [#532](https://github.com/powerhome/audiences/pull/532)
- scim proxy with local data [#531](https://github.com/powerhome/audiences/pull/531)
- Local audience calculations [#530](https://github.com/powerhome/audiences/pull/530)
- Local user and group info updated with TwoPercent [#519](https://github.com/powerhome/audiences/pull/519)

# Version 1.6 (2025-03-19)

- Prepackaged audiences-react in UJS [#510](https://github.com/powerhome/audiences/pull/510)

# Version 1.5.4 (2024-12-19)

- Fix `authenticate` / `authentication` configuration [#481](https://github.com/powerhome/audiences/pull/481)
- Paginage user requests in audiences instead of SCIM [#507](https://github.com/powerhome/audiences/pull/507)

# Version 1.5.3 (2024-12-19)

- Rollback breaking change introduced by 1.5.1 [#479](https://github.com/powerhome/audiences/pull/479)

# Version 1.5.2 (2024-12-19)

- Filter sensitive user data out of user list response [#473](https://github.com/powerhome/audiences/pull/473)

# Version 1.5.1 (2024-12-12)

- Fix SCIM proxy attributes format [#462](https://github.com/powerhome/audiences/pull/462)

# Version 1.5.0 (2024-12-12)

- SCIM proxy will only return data used by the UI [#451](https://github.com/powerhome/audiences/pull/451)

# Version 1.4.0 (2024-11-01)

- Add authentication hooks for Audiences controllers [#438](https://github.com/powerhome/audiences/pull/438)

# Version 1.3.1 (2024-10-11)

- Forward pagination parameters to SCIM on proxy [#397](https://github.com/powerhome/audiences/pull/397)
- Fix security flaw when setting extra users [#398](https://github.com/powerhome/audiences/pull/398)

# Version 1.3.0 (2024-09-03)

- Filter out inactive users by default [#382](https://github.com/powerhome/audiences/pull/382)

# Version 1.2.2 (2024-08-21)

- Permit configured resource attributes [#375](https://github.com/powerhome/audiences/pull/375)

# Version 1.2.1 (2024-08-06)

- Fix audiences URL helpers [#372](https://github.com/powerhome/audiences/pull/372)

# Version 1.2.0 (2024-07-24)

- Add `has_audience` and the ability to attach multiple audiences to the same owner [#363](https://github.com/powerhome/audiences/pull/363)
- Audiences.config/configure helpers [#359](https://github.com/powerhome/audiences/pull/359)
- Adjust user id to SCIM Protocol [#356](https://github.com/powerhome/audiences/pull/356)

# Version 1.1.2 (2024-06-18)

- Ignore empty groups in criterion [#354](https://github.com/powerhome/audiences/pull/354)

# Version 1.1.1 (2024-06-18)

- Fix default resource attributes [#342](https://github.com/powerhome/audiences/pull/342)

# Version 1.1.0 (2024-06-10)

- Bump a number of libraries (see release notes)

# Version 1.0.3 (2024-05-14)

- Fix PostgreSQL compability [#312](https://github.com/powerhome/audiences/pull/312)
- Fix audiences resources pagination [#313](https://github.com/powerhome/audiences/pull/313)

# Version 1.0.2 (2024-04-30)

- Fix mysql2 compability – drop sqlite3 [#292](https://github.com/powerhome/audiences/pull/292)

# Version 1.0.1 (2024-04-25)

- Release build adjustments

# Version 1.0 (2024-04-25)

- Inaugural release of Audiences
