# museum.goodvibes.gg

Katowice 2014 sticker craft museum, ranked by craft score. `site/` is a prebuilt static
copy of the skinsales.gg museum page and is deployed as it is (GitHub Pages, no build).

To update it, rebuild with the steps in `backend/scripts/craft_score_preview/README.md`
of `zizzard/skinsales` and copy the build over `site/`, keeping `site/CNAME`,
`site/.nojekyll` and `site/craft-score/` (forwards old `/craft-score/` links).

DNS: `museum` CNAME -> `zizzard.github.io`.
