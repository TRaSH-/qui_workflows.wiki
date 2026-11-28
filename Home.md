# TRaSH qui Workflows Wiki

This wiki documents ready-to-use [qui](https://github.com/autobrr/qui) workflows, grouped by media type. Each workflow is a `.json` file you can import directly into qui's **Automations** feature. See the [CHANGELOG](https://github.com/TRaSH-/qui_workflows/blob/main/CHANGELOG.md) for the full list of changes.

> New to qui workflows? See the [official Automations documentation](https://getqui.com/docs/features/automations) for a full breakdown of conditions, actions, and how workflows are evaluated.

> [!CAUTION]
> **Disclaimer**
> All workflows are tested for several days or weeks before release. Even so, the **Delete Workflows** still carry a small risk of unwanted data loss if a tracker reports incorrect or bad messages. I take no responsibility for data loss caused by tracker errors or failure to follow a standard. Use of these workflows is always your own responsibility.

---

## Table of Contents

- [Importing Workflows](#importing-workflows)
- [Series Workflows](#series-workflows)
  - [🏷️ Series Tagging Workflows](#️-series-tagging-workflows)
  - [🗑️ Series Delete Workflows](#️-series-delete-workflows)
  - [▶️ Series Resume & Recheck Workflows](#️-series-resume--recheck-workflows)
- [Movie Workflows](#movie-workflows)
  - [🏷️ Movie Tagging Workflows](#️-movie-tagging-workflows)
  - [🗑️ Movie Delete Workflows](#️-movie-delete-workflows)
  - [▶️ Movie Resume & Recheck Workflows](#️-movie-resume--recheck-workflows)
- [Scripts](#scripts)
- [Concepts & Tips](#concepts--tips)

---

## Importing Workflows

### Manual Import

To import a workflow manually:

1. Download the `.json` file you want.
2. In qui, go to **Automations** for the relevant instance.
3. Click **Import** and select the file.
4. Review the workflow, adjust any conditions or tracker patterns to match your setup, then enable it.

### Automated Import with qui-sync

[qui-sync](https://github.com/ProphetSe7en/qui-sync) is a companion tool that automates the import process and keeps your workflows in sync with a repository. Instead of importing files one by one, you point qui-sync at this repository as a subscription source and it handles the rest, including preserving your own tracker lists, enabled state, and intervals on every update.

> [!WARNING]
> Features are still being added, things may change, and there is a risk of unintended changes to your workflows. Always back up your qui workflows before applying any subscription update.

For questions, help getting started, or to report issues with qui-sync, use the **`#qui-sync`** support channel on the [TRaSH-Guides Discord](https://trash-guides.info/discord). You can find it under the **Community Apps** category. [Direct link to the channel](https://discord.com/channels/492590071455940612/1495687451531018352).

---

## Series Workflows

These workflows apply to torrents in your **Series** category.

### 🏷️ Series Tagging Workflows

Tagging workflows label your torrents so other workflows and you can easily identify and act on them.

| File                                     | What it does                                                                                                               |
| :--------------------------------------- | :------------------------------------------------------------------------------------------------------------------------- |
| `Tag noHL.json`                          | Tags any torrent that is **not hardlinked** with `noHL`.                                                                   |
| `Tag noHL Tier 1.json`                   | Tags noHL Tier 1 torrents with `~Tier1-noHL-21`.                                                                           |
| `Tag noHL Tier 2.json`                   | Tags noHL Tier 2 torrents with `~Tier2-noHL-21`.                                                                           |
| `Tag noHL Tier 3.json`                   | Tags noHL Tier 3 torrents with `~Tier3-noHL-21`.                                                                           |
| `Tag Tier 1.json`                        | Tags Tier 1 torrents with `Tier1`.                                                                                         |
| `Tag Tier 2.json`                        | Tags Tier 2 torrents with `Tier2`.                                                                                         |
| `Tag Tier 3.json`                        | Tags Tier 3 torrents with `Tier3`.                                                                                         |
| `Tag Season Pack.json`                   | Tags season pack torrents with `Season Pack`.                                                                              |
| `Tag Single Episodes.json`               | Tags individual episode torrents with `Episodes`.                                                                          |
| `Tag Season Pack Exists.json`            | Tags single episodes if you have the season pack.                                                                          |
| `Tag Min Seeds Not Met.json`             | Tags torrents that do not meet the minimum seeder requirement.                                                             |
| `Tag problem cross-seeds.json`           | Tags cross-seeds that have issues with `~problem_cross-seeds`.                                                             |
| `Tag + Upload Limit Tier 2 (2 MBs).json` | Tags Tier 2 torrents with `~2MB/s` and caps their upload speed at **2 MB/s** once their ratio exceeds 2.0.                 |
| `Tag + Upload Limit Tier 3 (1 MBs).json` | Tags Tier 3 torrents with `~1MB/s` and caps their upload speed at **1 MB/s** once their ratio exceeds 2.0.                 |
| `Tag + Upload Limit Tier 3 (1 KBs).json` | Tags Tier 3 torrents and caps their upload speed at **1 KB/s** once their ratio exceeds 2.0. See the note below the table. |

> [!NOTE]
> **How does "Tag + Upload Limit Tier 3 (1 KBs)" work?**
> This limit slows Tier 3 down even more, depending on the number of seeders at any given time, with an interval. If the seeder count drops below a set number, it raises the upload speed to the maximum you choose. When the interval ends, it lowers the speed again. This gives higher tiers more connections. At best it reduces load, but mostly it solves the 20-upload limit. If you have several slowed Tier 3 torrents and **Do not count slow torrents in these limits** is enabled, those torrents no longer count toward active connections. At reduced speed, they barely affect your resources.

### 🗑️ Series Delete Workflows

Delete workflows automatically remove torrents that meet certain conditions, keeping your client tidy.

| File                                                      | What it does                                                                                                                          |
| :-------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------ |
| `Delete Single Episodes if you have the Season Pack.json` | Deletes single episodes if you have the season pack.                                                                                  |
| `Delete noHL Tier 1.json`                                 | Deletes noHL Tier 1 **season packs** after 21 days. If the torrent has 3 or fewer seeders, it keeps seeding instead of being deleted. |
| `Delete noHL Tier 2.json`                                 | Deletes noHL Tier 2 torrents after 21 days.                                                                                           |
| `Delete noHL Tier 3.json`                                 | Deletes noHL Tier 3 torrents after 21 days.                                                                                           |
| `Delete problem cross-seeds.json`                         | Deletes cross-seeds that have errors or issues.                                                                                       |
| `Delete stalled downloads.json`                           | Deletes downloads that are stuck and no longer making progress.                                                                       |
| `Delete unregistered torrents.json`                       | Deletes torrents that are no longer registered on the tracker, but only after three days of inactivity.                               |

> [!NOTE]
> **Why does "Delete noHL Tier 1" only target season packs?**
> Individual episodes are left alone on purpose. When a tracker replaces separate episodes with a season pack, the episode torrents become orphaned and are cleaned up automatically by qui's [Orphan Scan](https://getqui.com/docs/features/orphan-scan). Deleting episodes early could negatively affect your average seeding time.

> [!NOTE]
> **How do the seeding time workflows work?**
> The noHL Tier 1-3 delete workflows and **Delete Single Episodes if you have the Season Pack** check **Seeding Time** instead of Completion Time. This prevents torrents from stopping before the preferred 21-day seeding period is reached.

> [!NOTE]
> **Delete unregistered torrents** has a safeguard to prevent BHD false positives from deleting valid torrents: unregistered torrents are removed only after three days of inactivity. It also has special handling for BHD tracker error messages, plus a separate group for SP. SP sends a tracker error when it rejects a `.torrent`, so its group works like the BHD one.

### ▶️ Series Resume & Recheck Workflows

These workflows help recover cross-seeds that have stopped or stalled unexpectedly.

| File                                                  | What it does                                                                     |
| :---------------------------------------------------- | :------------------------------------------------------------------------------- |
| `Resume stopped cross-seeds (90%).json`               | Resumes cross-seeds that are paused but have reached **90% or more** completion. |
| `Force recheck stopped cross-seeds ( 90%).json`       | Triggers a data recheck on cross-seeds that are paused with **<90%** completion. |
| `Resume If torrent gets Completed for no reason.json` | Resumes a torrent that gets marked as Completed (stopped) for no reason.         |

---

## Movie Workflows

These workflows apply to torrents in your **Movies** category. They mirror the Series workflows, minus the season pack-specific ones.

### 🏷️ Movie Tagging Workflows

| File                                     | What it does                                                                                                               |
| :--------------------------------------- | :------------------------------------------------------------------------------------------------------------------------- |
| `Tag noHL.json`                          | Tags any torrent that is **not hardlinked** with `noHL`.                                                                   |
| `Tag noHL Tier 1.json`                   | Tags noHL Tier 1 torrents with `~Tier1-noHL-21`.                                                                           |
| `Tag noHL Tier 2.json`                   | Tags noHL Tier 2 torrents with `~Tier2-noHL-21`.                                                                           |
| `Tag noHL Tier 3.json`                   | Tags noHL Tier 3 torrents with `~Tier3-noHL-21`.                                                                           |
| `Tag Tier 1.json`                        | Tags Tier 1 torrents with `Tier1`.                                                                                         |
| `Tag Tier 2.json`                        | Tags Tier 2 torrents with `Tier2`.                                                                                         |
| `Tag Tier 3.json`                        | Tags Tier 3 torrents with `Tier3`.                                                                                         |
| `Tag Min Seeds Not Met.json`             | Tags torrents that do not meet the minimum seeder requirement.                                                             |
| `Tag problem cross-seeds.json`           | Tags cross-seeds that have issues with `~problem_cross-seeds`.                                                             |
| `Tag + Upload Limit Tier 2 (2 MBs).json` | Tags Tier 2 torrents with `~2MB/s` and caps their upload speed at **2 MB/s** once their ratio exceeds 2.0.                 |
| `Tag + Upload Limit Tier 3 (1 MBs).json` | Tags Tier 3 torrents with `~1MB/s` and caps their upload speed at **1 MB/s** once their ratio exceeds 2.0.                 |
| `Tag + Upload Limit Tier 3 (1 KBs).json` | Tags Tier 3 torrents and caps their upload speed at **1 KB/s** once their ratio exceeds 2.0. See the note below the table. |

> [!NOTE]
> **How does "Tag + Upload Limit Tier 3 (1 KBs)" work?**
> This limit slows Tier 3 down even more, depending on the number of seeders at any given time, with an interval. If the seeder count drops below a set number, it raises the upload speed to the maximum you choose. When the interval ends, it lowers the speed again. This gives higher tiers more connections. At best it reduces load, but mostly it solves the 20-upload limit. If you have several slowed Tier 3 torrents and **Do not count slow torrents in these limits** is enabled, those torrents no longer count toward active connections. At reduced speed, they barely affect your resources.

### 🗑️ Movie Delete Workflows

| File                                | What it does                                                                                                                  |
| :---------------------------------- | :---------------------------------------------------------------------------------------------------------------------------- |
| `Delete noHL Tier 1.json`           | Deletes noHL Tier 1 torrents after 21 days. If the torrent has 3 or fewer seeders, it keeps seeding instead of being deleted. |
| `Delete noHL Tier 2.json`           | Deletes noHL Tier 2 torrents after 21 days.                                                                                   |
| `Delete noHL Tier 3.json`           | Deletes noHL Tier 3 torrents after 21 days.                                                                                   |
| `Delete problem cross-seeds.json`   | Deletes cross-seeds that have errors or issues.                                                                               |
| `Delete stalled downloads.json`     | Deletes downloads that are stuck and no longer making progress.                                                               |
| `Delete unregistered torrents.json` | Deletes torrents that are no longer registered on the tracker, but only after three days of inactivity.                       |

> [!NOTE]
> **How do the seeding time workflows work?**
> The noHL Tier 1-3 delete workflows check **Seeding Time** instead of Completion Time. This prevents torrents from stopping before the preferred 21-day seeding period is reached.

> [!NOTE]
> **Delete unregistered torrents** has a safeguard to prevent BHD false positives from deleting valid torrents: unregistered torrents are removed only after three days of inactivity. It also has special handling for BHD tracker error messages, plus a separate group for SP. SP sends a tracker error when it rejects a `.torrent`, so its group works like the BHD one.

### ▶️ Movie Resume & Recheck Workflows

| File                                                  | What it does                                                                     |
| :---------------------------------------------------- | :------------------------------------------------------------------------------- |
| `Resume stopped cross-seeds (90%).json`               | Resumes cross-seeds that are paused but have reached **90% or more** completion. |
| `Force recheck stopped cross-seeds ( 90%).json`       | Triggers a data recheck on cross-seeds that are paused with **<90%** completion. |
| `Resume If torrent gets Completed for no reason.json` | Resumes a torrent that gets marked as Completed (stopped) for no reason.         |

---

## Scripts

Standalone Python scripts for tasks outside of qui's built-in Automations feature.

| Script                       | What it does                                                                                                                                                                                      |
| :--------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `qbittorrent_auto_tagger.py` | Automatically tags newly added torrents. Individual episode files are tagged with `Episodes`; season packs are tagged with `Season`. Useful for excluding individual episodes from cross-seeding. |

---

## Concepts & Tips

### Tiers

Tiers are personal preference groups. There is no single correct setup. A common approach:

- **Tier 1**: Your most preferred trackers, or those where you most want to build ratio.
- **Tier 2**: Secondary trackers with moderate priority.
- **Tier 3**: Lower-priority trackers, often with upload speed limits applied once a target ratio is reached.

You can move a tracker to a different tier at any time.

### noHL (Not Hardlinked)

A torrent tagged `noHL` means its files are **not hardlinked** to your media library. This typically happens when a media manager like Sonarr or Radarr imports a file without creating a hardlink, for example, when the torrent data and the media library are on different drives or filesystems.

> [!TIP]
> For more information on an optimal share and folder setup, see [TRaSH-Guides](https://trash-guides.info/File-and-Folder-Structure/).

Torrents tagged as `noHL` are candidates for cleanup after 21 days.

> For multi-instance setups, see qui's `HARDLINK_SCOPE_CROSS` field in the [Automations docs](https://getqui.com/docs/features/automations#cross-instance-hardlink-detection) for accurate noHL detection across all instances.

### Cross-Seeding

Cross-seeding means adding the same content from a different tracker so you can seed it there without downloading it again. The cross-seed workflows here handle common edge cases:

- **Problem cross-seeds**: Torrents that have errors and need to be removed.
- **Stopped cross-seeds**: Torrents paused mid-download that need to be force-rechecked or resumed.

qui has built-in cross-seed awareness in its delete actions. For example, `deleteWithFilesPreserveCrossSeeds` removes a torrent from the client but keeps the files on disk if a cross-seed is still using them.

### Dry Runs

Before any delete workflow runs for real, you can test it safely using qui's built-in dry-run feature. In the Automations UI, open a workflow and click **Dry-run now** to see exactly which torrents would be affected, without making any changes.
