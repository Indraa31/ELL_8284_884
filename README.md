# Natural Language Processing — course website template

Semester II, 2026–27 · IIT Delhi

A clean starting point derived from the supplied Jekyll course site. It contains no previous-course slides, quizzes, solutions, spreadsheets, lecture/assignment records, course staff photos, or old assessment and schedule data. The existing institutional logo, design, layouts, navigation, and Jekyll dependencies are retained.

## Configure the site

- `_config.yml`: course code, title, semester, description, calendar embed URL, and GitHub Pages address. The URL and base path are set for `Indraa31/NLP_Sem2_26_27`.
- `_config_local.yml`: corresponding standalone local-preview configuration.
- `_data/people.yml`: staff names, profile paths, and links. Profile photos go in `_images/pp/`.
- `_data/logistics.yml`, `_data/late_policy.yml`, `_data/previous_offering.yml`: course logistics, assessment, late policy, and previous offerings.
- `course-plan.md`, `resources.md`, `tutorials.md`: edit the page content when confirmed.

## Add materials

Copy an appropriate example from `templates/` into the corresponding collection (`_lectures`, `_quizzes`, `_assignments`, `_events`, `_announcements`) and rename it to a `.md` file. Update all example titles, timestamps, descriptions, and links. The templates directory is excluded from the published website.

Upload actual files into the appropriate `static_files/` subdirectories: `ppts`, `exams`, `tutorials`, `assignments`, or `books`. Add download links only after the file exists. The zero-byte `.gitkeep` files simply preserve otherwise-empty directories in Git; they are not downloadable course content.

## Local preview and GitHub Pages

With Ruby and Bundler installed, run `bundle install`, then `bundle exec jekyll serve --config _config_local.yml`.

For GitHub Pages, upload the **contents** of the extracted folder into the repository root, including the dotfiles, then select the publishing branch (normally `main`) and `/ (root)` in Settings → Pages. The intended URL is https://indraa31.github.io/NLP_Sem2_26_27/.

If replacing an existing repository, remove obsolete files from the repository first; copying this template over old files alone will not delete them. Do not commit generated `_site/` output. Previously committed files may still exist in Git history.
