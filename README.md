# LJT-Homepage

Personal homepage of Junteng Liu, built with the [Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template.

The site contains an About page with academic background, research experience, publications, skills and contact information, and a Publications page listing the same publications.

## Build locally

```bash
bundle install
bundle exec jekyll serve
```

## Publish

In the repository's **Settings → Pages**, choose **GitHub Actions** as the build and deployment source. Pushes to `master` are then built and deployed by `.github/workflows/jekyll.yml`.