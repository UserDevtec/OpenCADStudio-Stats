# OpenCADStudio downloads

GitHub release asset downloads for [HakanSeven12/OpenCADStudio](https://github.com/HakanSeven12/OpenCADStudio/releases).

<!-- download-stats:start -->
Last updated **2026-12-22 10:46 UTC** · Today follows Europe/Amsterdam time.

| Last hour | Today | Last 7 days | Latest release (`v2026.52`) | All time |
| ---: | ---: | ---: | ---: | ---: |
| 1,515 | 2,407 | 27,912 | 6,536 | 314,906 |

<!-- download-stats:end -->

![Download growth over the last 24 hours](stats/download-growth-24h.svg)

<details>
<summary>Last 7 and 30 days</summary>

![Download growth over the last 7 days](stats/download-growth-7d.svg)

![Download growth over the last 30 days](stats/download-growth-30d.svg)

</details>

[Latest data](stats/downloads.json) · [History](stats/download-history.json)

## Generated graphs

```text
stats/download-growth-24h.svg
stats/download-growth-7d.svg
stats/download-growth-30d.svg
```

It also generates:

```text
stats/downloads.json
stats/download-history.json
stats/downloads-today.json
stats/downloads-hour.json
stats/downloads-week.json
stats/downloads-latest-release.json
stats/downloads-total.json
```

## Install

Upload all files to the root of your own GitHub repository.

Then go to:

**Settings > Actions > General > Workflow permissions**

Choose:

**Read and write permissions**

Save it.

Then run:

**Actions > Update OpenCADStudio download growth > Run workflow**

The first execution is the baseline. After the next measurements, the line begins to grow.

## Put the line graph in your README

Replace `YOUR_GITHUB_USERNAME` and `YOUR_REPOSITORY`.

### Last 24 hours

```md
![OpenCADStudio download growth](https://raw.githubusercontent.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY/main/stats/download-growth-24h.svg)
```

### Last 7 days

```md
![OpenCADStudio 7 day download growth](https://raw.githubusercontent.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY/main/stats/download-growth-7d.svg)
```

### Last 30 days

```md
![OpenCADStudio 30 day download growth](https://raw.githubusercontent.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY/main/stats/download-growth-30d.svg)
```

## Badges

### Downloads today

```md
![Downloads today](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY/main/stats/downloads-today.json)
```

### Downloads last hour

```md
![Downloads last hour](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY/main/stats/downloads-hour.json)
```

### Downloads last 7 days

```md
![Downloads last 7 days](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY/main/stats/downloads-week.json)
```

### Latest release downloads

```md
![Latest release downloads](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY/main/stats/downloads-latest-release.json)
```

### Total downloads

```md
![Total downloads](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY/main/stats/downloads-total.json)
```

## Refresh rate

The workflow targets one measurement every 5 minutes.

The history file keeps the last 30 days, which is about 8,640 measurements at that interval.

## Change repository

Edit:

```text
.github/workflows/update-download-stats.yml
```

and change:

```yaml
env:
  TARGET_REPO: HakanSeven12/OpenCADStudio
  TARGET_TIMEZONE: Europe/Amsterdam
```
