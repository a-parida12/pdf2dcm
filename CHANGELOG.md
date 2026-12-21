# CHANGELOG


## v0.8.0 (2026-12-21)

### Features

- Require Python 3.11+ and update CI workflows
  ([`512bf40`](https://github.com/a-parida12/pdf2dcm/commit/512bf4067afb90ef1f981db694aa577fc8b0597d))


## v0.7.3 (2026-12-21)

### Bug Fixes

- **deps**: Bump pillow
  ([`d3dbd8b`](https://github.com/a-parida12/pdf2dcm/commit/d3dbd8b48a42bd6b1b6b2ff8fb11a0e4935f73f0))

bump pillow to 13.0.0 on Python 3.11+ for security fixes

### Build System

- **deps-dev**: Bump virtualenv from 21.3.3 to 21.14.13
  ([#89](https://github.com/a-parida12/pdf2dcm/pull/89),
  [`70cd710`](https://github.com/a-parida12/pdf2dcm/commit/70cd710ce715ea6ca45bde7c64d595e3073fbcfa))

Bumps [virtualenv](https://github.com/pypa/virtualenv) from 21.3.3 to 21.14.13. - [Release
  notes](https://github.com/pypa/virtualenv/releases) -
  [Changelog](https://github.com/pypa/virtualenv/blob/main/docs/changelog.rst) -
  [Commits](https://github.com/pypa/virtualenv/compare/21.3.3...21.14.13)

--- updated-dependencies: - dependency-name: virtualenv dependency-version: 21.14.13

dependency-type: indirect

...

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>


## v0.7.2 (2026-08-12)

### Bug Fixes

- Update Poetry version during releases
  ([`e519591`](https://github.com/a-parida12/pdf2dcm/commit/e5195911fec35c11690aa3416eb03221311614c7))


## v0.7.1 (2026-08-12)

### Bug Fixes

- Publish release distributions to PyPI
  ([`4745d85`](https://github.com/a-parida12/pdf2dcm/commit/4745d85318df995ce780bdb9fcefd2141ee88ff4))


## v0.7.0 (2026-08-12)

### Build System

- **deps**: Bump pillow from 12.2.0 to 12.3.0 ([#85](https://github.com/a-parida12/pdf2dcm/pull/85),
  [`9a143c0`](https://github.com/a-parida12/pdf2dcm/commit/9a143c0f6bdbe19afee9e48e7607ecda61a09ec7))

Bumps [pillow](https://github.com/python-pillow/Pillow) from 12.2.0 to 12.3.0. - [Release
  notes](https://github.com/python-pillow/Pillow/releases) -
  [Changelog](https://github.com/python-pillow/Pillow/blob/main/CHANGES.rst) -
  [Commits](https://github.com/python-pillow/Pillow/compare/12.2.0...12.3.0)

--- updated-dependencies: - dependency-name: pillow dependency-version: 12.3.0

dependency-type: direct:production

...

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

### Features

- Infer DICOM VR for missing metadata fields
  ([`44a2a12`](https://github.com/a-parida12/pdf2dcm/commit/44a2a12a8b4d051c25de5edaa04551ca43185290))


## v0.6.1 (2026-07-22)

### Bug Fixes

- Remove Dataset.is_little_endian/is_implicit_VR removed in pydicom 3
  ([#84](https://github.com/a-parida12/pdf2dcm/pull/84),
  [`804d0fe`](https://github.com/a-parida12/pdf2dcm/commit/804d0fe0513b8da2bf134cae30bfd6d092e394fd))

### Continuous Integration

- **release**: Add permissions and fix token config — closes #82
  ([`40fcd42`](https://github.com/a-parida12/pdf2dcm/commit/40fcd427f54180e821ea63a49883b134cd62d3b5))

* docs(info): update info on the app

* docs(README): fix grammar

* ci(release): add permissions and fix token config — closes #82

- **release**: Configure git auth for semantic-release to avoid interactive prompts
  ([`a3de3bb`](https://github.com/a-parida12/pdf2dcm/commit/a3de3bb94fed629d61a406c363a86a70577e9cbd))

- **release**: Quote Python version to fix YAML parsing - 3.10 being parsed as 3.1
  ([`aeb290a`](https://github.com/a-parida12/pdf2dcm/commit/aeb290a256935a2e10aa20cdeb775732953245b6))

- **release**: Use GITHUB_TOKEN and fix step order
  ([`3746424`](https://github.com/a-parida12/pdf2dcm/commit/374642405d4db220a30340c92dea74c442964107))

- Move checkout step before setup-python - This fixes 'could not read Username' authentication error


## v0.6.0 (2026-05-15)

### Build System

- **deps-dev**: Bump gitpython from 3.1.41 to 3.1.50
  ([#79](https://github.com/a-parida12/pdf2dcm/pull/79),
  [`23599cf`](https://github.com/a-parida12/pdf2dcm/commit/23599cf833bb962452ef1af2c67c56c2bd9b6a6c))

Bumps [gitpython](https://github.com/gitpython-developers/GitPython) from 3.1.41 to 3.1.50. -
  [Release notes](https://github.com/gitpython-developers/GitPython/releases) -
  [Changelog](https://github.com/gitpython-developers/GitPython/blob/main/CHANGES) -
  [Commits](https://github.com/gitpython-developers/GitPython/compare/3.1.41...3.1.50)

--- updated-dependencies: - dependency-name: gitpython dependency-version: 3.1.50

dependency-type: indirect

...

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

- **deps-dev**: Bump jinja2 from 3.1.5 to 3.1.6
  ([#74](https://github.com/a-parida12/pdf2dcm/pull/74),
  [`c861fdf`](https://github.com/a-parida12/pdf2dcm/commit/c861fdfb39561a9f36dbac9512a9e26f4f9f3fa8))

Bumps [jinja2](https://github.com/pallets/jinja) from 3.1.5 to 3.1.6. - [Release
  notes](https://github.com/pallets/jinja/releases) -
  [Changelog](https://github.com/pallets/jinja/blob/main/CHANGES.rst) -
  [Commits](https://github.com/pallets/jinja/compare/3.1.5...3.1.6)

--- updated-dependencies: - dependency-name: jinja2 dependency-type: indirect

...

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

- **deps-dev**: Bump virtualenv from 20.26.6 to 20.36.1
  ([#76](https://github.com/a-parida12/pdf2dcm/pull/76),
  [`f4d2f2d`](https://github.com/a-parida12/pdf2dcm/commit/f4d2f2da59cb259f6dc50a2faf3c39b4eed5c97b))

Bumps [virtualenv](https://github.com/pypa/virtualenv) from 20.26.6 to 20.36.1. - [Release
  notes](https://github.com/pypa/virtualenv/releases) -
  [Changelog](https://github.com/pypa/virtualenv/blob/main/docs/changelog.rst) -
  [Commits](https://github.com/pypa/virtualenv/compare/20.26.6...20.36.1)

--- updated-dependencies: - dependency-name: virtualenv dependency-version: 20.36.1

dependency-type: indirect

...

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

### Continuous Integration

- **docs**: Update actions
  ([`6a1d1de`](https://github.com/a-parida12/pdf2dcm/commit/6a1d1de3504ea8962db683aef885c0389c506f5f))

### Documentation

- **license**: Update copyright year(s) ([#75](https://github.com/a-parida12/pdf2dcm/pull/75),
  [`36c26cf`](https://github.com/a-parida12/pdf2dcm/commit/36c26cfe6f3159dd617b5c9362802a2019f392c5))

Co-authored-by: github-actions <github-actions@github.com>

### Features

- **release**: Update deps
  ([`fdf1bf8`](https://github.com/a-parida12/pdf2dcm/commit/fdf1bf8780238041655dd88a49be6fdeee85664d))

* docs: add module docstrings for issue 29

* ci: run coverage via poetry

* ci: split pytest matrix from coverage

* feat(release): prepare minor release — enable PyPI publish and update deps


## v0.5.2 (2025-03-24)

### Bug Fixes

- **version**: Sync version in prints
  ([`67fe736`](https://github.com/a-parida12/pdf2dcm/commit/67fe7368cf4c98bd396ef48b46c845612a3336d4))

* Create SECURITY.md (#67)

* build(deps-dev): bump jinja2 from 3.1.4 to 3.1.5 (#68)

Bumps [jinja2](https://github.com/pallets/jinja) from 3.1.4 to 3.1.5. - [Release
  notes](https://github.com/pallets/jinja/releases) -
  [Changelog](https://github.com/pallets/jinja/blob/main/CHANGES.rst) -
  [Commits](https://github.com/pallets/jinja/compare/3.1.4...3.1.5)

--- updated-dependencies: - dependency-name: jinja2 dependency-type: indirect

...

* docs(license): update copyright year(s) (#69)

* build(deps-dev): bump virtualenv from 20.23.0 to 20.26.6 (#70)

Bumps [virtualenv](https://github.com/pypa/virtualenv) from 20.23.0 to 20.26.6. - [Release
  notes](https://github.com/pypa/virtualenv/releases) -
  [Changelog](https://github.com/pypa/virtualenv/blob/main/docs/changelog.rst) -
  [Commits](https://github.com/pypa/virtualenv/compare/20.23.0...20.26.6)

--- updated-dependencies: - dependency-name: virtualenv dependency-type: indirect

* fix(version): sync version in prints

fixes #66

---------

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

Co-authored-by: github-actions <github-actions@github.com>


## v0.5.1 (2025-03-24)

### Bug Fixes

- **version**: Sync version in prints
  ([`4fc3a04`](https://github.com/a-parida12/pdf2dcm/commit/4fc3a044189776b24c0e98b8d10e8bfe84297820))

fixes #66

### Build System

- **deps**: Bump pillow from 10.2.0 to 10.3.0 ([#60](https://github.com/a-parida12/pdf2dcm/pull/60),
  [`59fd3be`](https://github.com/a-parida12/pdf2dcm/commit/59fd3be1c17c52e8eda34f4d557097f1c620f6c4))

Bumps [pillow](https://github.com/python-pillow/Pillow) from 10.2.0 to 10.3.0. - [Release
  notes](https://github.com/python-pillow/Pillow/releases) -
  [Changelog](https://github.com/python-pillow/Pillow/blob/main/CHANGES.rst) -
  [Commits](https://github.com/python-pillow/Pillow/compare/10.2.0...10.3.0)

--- updated-dependencies: - dependency-name: pillow dependency-type: direct:production

...

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

- **deps-dev**: Bump jinja2 from 3.1.3 to 3.1.4
  ([#63](https://github.com/a-parida12/pdf2dcm/pull/63),
  [`ea4a919`](https://github.com/a-parida12/pdf2dcm/commit/ea4a919d39a334505f892009880d065075525203))

Bumps [jinja2](https://github.com/pallets/jinja) from 3.1.3 to 3.1.4. - [Release
  notes](https://github.com/pallets/jinja/releases) -
  [Changelog](https://github.com/pallets/jinja/blob/main/CHANGES.rst) -
  [Commits](https://github.com/pallets/jinja/compare/3.1.3...3.1.4)

--- updated-dependencies: - dependency-name: jinja2 dependency-type: indirect

...

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

- **deps-dev**: Bump jinja2 from 3.1.4 to 3.1.5
  ([#68](https://github.com/a-parida12/pdf2dcm/pull/68),
  [`f6223e4`](https://github.com/a-parida12/pdf2dcm/commit/f6223e44df43e6c681ff237c4b0f55a98a4be694))

Bumps [jinja2](https://github.com/pallets/jinja) from 3.1.4 to 3.1.5. - [Release
  notes](https://github.com/pallets/jinja/releases) -
  [Changelog](https://github.com/pallets/jinja/blob/main/CHANGES.rst) -
  [Commits](https://github.com/pallets/jinja/compare/3.1.4...3.1.5)

--- updated-dependencies: - dependency-name: jinja2 dependency-type: indirect

...

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

- **deps-dev**: Bump setuptools from 67.7.2 to 70.0.0
  ([#65](https://github.com/a-parida12/pdf2dcm/pull/65),
  [`3f2e00c`](https://github.com/a-parida12/pdf2dcm/commit/3f2e00cd80b1df4d7f7d7f7fed138b00743a60de))

Bumps [setuptools](https://github.com/pypa/setuptools) from 67.7.2 to 70.0.0. - [Release
  notes](https://github.com/pypa/setuptools/releases) -
  [Changelog](https://github.com/pypa/setuptools/blob/main/NEWS.rst) -
  [Commits](https://github.com/pypa/setuptools/compare/v67.7.2...v70.0.0)

--- updated-dependencies: - dependency-name: setuptools dependency-type: indirect

...

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

- **deps-dev**: Bump virtualenv from 20.23.0 to 20.26.6
  ([#70](https://github.com/a-parida12/pdf2dcm/pull/70),
  [`c17f41e`](https://github.com/a-parida12/pdf2dcm/commit/c17f41ed5254b09655b164100b9ae4fc7bf177ce))

Bumps [virtualenv](https://github.com/pypa/virtualenv) from 20.23.0 to 20.26.6. - [Release
  notes](https://github.com/pypa/virtualenv/releases) -
  [Changelog](https://github.com/pypa/virtualenv/blob/main/docs/changelog.rst) -
  [Commits](https://github.com/pypa/virtualenv/compare/20.23.0...20.26.6)

--- updated-dependencies: - dependency-name: virtualenv dependency-type: indirect

...

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

- **deps-dev**: Bump zipp from 3.15.0 to 3.19.1
  ([#64](https://github.com/a-parida12/pdf2dcm/pull/64),
  [`bfd5117`](https://github.com/a-parida12/pdf2dcm/commit/bfd5117439ff351f865364e634f25c6a9b867427))

Bumps [zipp](https://github.com/jaraco/zipp) from 3.15.0 to 3.19.1. - [Release
  notes](https://github.com/jaraco/zipp/releases) -
  [Changelog](https://github.com/jaraco/zipp/blob/main/NEWS.rst) -
  [Commits](https://github.com/jaraco/zipp/compare/v3.15.0...v3.19.1)

--- updated-dependencies: - dependency-name: zipp dependency-type: indirect

...

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

### Continuous Integration

- **actions**: Version updates
  ([`4c6df89`](https://github.com/a-parida12/pdf2dcm/commit/4c6df89fac00a5571fe121ab045dbc798e098262))

- **docs**: Update build docs for pdoc
  ([`c29e7ac`](https://github.com/a-parida12/pdf2dcm/commit/c29e7ac3629cebee509acded1048518b31a7cc0d))

### Documentation

- **license**: Update copyright year(s) ([#69](https://github.com/a-parida12/pdf2dcm/pull/69),
  [`3645929`](https://github.com/a-parida12/pdf2dcm/commit/3645929a725e00897f8296a1058bf5755cb53349))

Co-authored-by: github-actions <github-actions@github.com>

- **link**: Update link to the pdoc page on pypi
  ([`ca55cad`](https://github.com/a-parida12/pdf2dcm/commit/ca55cad8ffa4ab871f19c9dcf0a16f06910473f1))

- **pdoc**: Replacing pdoc3 with pdoc
  ([`ddcef2e`](https://github.com/a-parida12/pdf2dcm/commit/ddcef2e3102beb30e0b2375b4d8239cf70138489))


## v0.5.0 (2024-01-31)

### Build System

- **deps**: Bump pillow from 10.0.1 to 10.2.0 ([#58](https://github.com/a-parida12/pdf2dcm/pull/58),
  [`a59ca10`](https://github.com/a-parida12/pdf2dcm/commit/a59ca10143640610c940c73733c147b3fbb5e7f5))

Bumps [pillow](https://github.com/python-pillow/Pillow) from 10.0.1 to 10.2.0. - [Release
  notes](https://github.com/python-pillow/Pillow/releases) -
  [Changelog](https://github.com/python-pillow/Pillow/blob/main/CHANGES.rst) -
  [Commits](https://github.com/python-pillow/Pillow/compare/10.0.1...10.2.0)

--- updated-dependencies: - dependency-name: pillow dependency-type: direct:production

...

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

- **deps**: Bump pillow from 9.5.0 to 10.0.1 ([#50](https://github.com/a-parida12/pdf2dcm/pull/50),
  [`0a69308`](https://github.com/a-parida12/pdf2dcm/commit/0a693085215cb90abb5b2056776baf9cbe986d8d))

Bumps [pillow](https://github.com/python-pillow/Pillow) from 9.5.0 to 10.0.1. - [Release
  notes](https://github.com/python-pillow/Pillow/releases) -
  [Changelog](https://github.com/python-pillow/Pillow/blob/main/CHANGES.rst) -
  [Commits](https://github.com/python-pillow/Pillow/compare/9.5.0...10.0.1)

--- updated-dependencies: - dependency-name: pillow dependency-type: direct:production

...

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

- **deps-dev**: Bump gitpython from 3.1.31 to 3.1.37
  ([#51](https://github.com/a-parida12/pdf2dcm/pull/51),
  [`9a5b9e7`](https://github.com/a-parida12/pdf2dcm/commit/9a5b9e76f93b1eed0480e55c63ebbb2087ccaa15))

Bumps [gitpython](https://github.com/gitpython-developers/GitPython) from 3.1.31 to 3.1.37. -
  [Release notes](https://github.com/gitpython-developers/GitPython/releases) -
  [Changelog](https://github.com/gitpython-developers/GitPython/blob/main/CHANGES) -
  [Commits](https://github.com/gitpython-developers/GitPython/compare/3.1.31...3.1.37)

--- updated-dependencies: - dependency-name: gitpython dependency-type: indirect

...

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

- **deps-dev**: Bump gitpython from 3.1.37 to 3.1.41
  ([#55](https://github.com/a-parida12/pdf2dcm/pull/55),
  [`f0266b0`](https://github.com/a-parida12/pdf2dcm/commit/f0266b0e38ec0916fc5ebb981b7a4106ecfd2cbf))

Bumps [gitpython](https://github.com/gitpython-developers/GitPython) from 3.1.37 to 3.1.41. -
  [Release notes](https://github.com/gitpython-developers/GitPython/releases) -
  [Changelog](https://github.com/gitpython-developers/GitPython/blob/main/CHANGES) -
  [Commits](https://github.com/gitpython-developers/GitPython/compare/3.1.37...3.1.41)

--- updated-dependencies: - dependency-name: gitpython dependency-type: indirect

...

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

- **deps-dev**: Bump jinja2 from 3.1.2 to 3.1.3
  ([#54](https://github.com/a-parida12/pdf2dcm/pull/54),
  [`88b7d87`](https://github.com/a-parida12/pdf2dcm/commit/88b7d87f9446c61d4cb8a9c845ea70923b803c3d))

Bumps [jinja2](https://github.com/pallets/jinja) from 3.1.2 to 3.1.3. - [Release
  notes](https://github.com/pallets/jinja/releases) -
  [Changelog](https://github.com/pallets/jinja/blob/main/CHANGES.rst) -
  [Commits](https://github.com/pallets/jinja/compare/3.1.2...3.1.3)

--- updated-dependencies: - dependency-name: jinja2 dependency-type: indirect

...

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

### Continuous Integration

- **semrel**: Update version ([#57](https://github.com/a-parida12/pdf2dcm/pull/57),
  [`c6a2474`](https://github.com/a-parida12/pdf2dcm/commit/c6a24746a06ae8f7696467846dc0b0ceca8a6027))

- **workflows**: Update actions versions ([#47](https://github.com/a-parida12/pdf2dcm/pull/47),
  [`a7e51d4`](https://github.com/a-parida12/pdf2dcm/commit/a7e51d453c9d3248c049f8c18be814257a2f2b0f))

### Documentation

- **license**: Update copyright year(s) ([#52](https://github.com/a-parida12/pdf2dcm/pull/52),
  [`9732fa3`](https://github.com/a-parida12/pdf2dcm/commit/9732fa3c80707ace6c4edecd9f3f20549b9fe434))

Co-authored-by: github-actions <github-actions@github.com>

- **LICENSE**: Update year ([#45](https://github.com/a-parida12/pdf2dcm/pull/45),
  [`d539299`](https://github.com/a-parida12/pdf2dcm/commit/d539299da2902fe644f2e0c18c6850adb7ad67f3))

### Features

- **repersonlization**: Add customizable fields
  ([#59](https://github.com/a-parida12/pdf2dcm/pull/59),
  [`c966787`](https://github.com/a-parida12/pdf2dcm/commit/c966787741e88599f6843763ac41dedbb225678f))

* feat: add customize repersonalization fields

* update readme

* Added file with accession number

* Add test for custom fields

---------

Co-authored-by: Ashley Rudelsheim <49853479+ashrude@users.noreply.github.com>

Co-authored-by: Ashley Rudelsheim <ashley.rudelsheim@itsphere.ca>

Co-authored-by: Ashley Rudelsheim <ashley@e.ashleyr.ca>


## v0.4.1 (2023-03-16)

### Bug Fixes

- **personalization**: Removed non dicom standard UID generation
  ([`db9eae8`](https://github.com/a-parida12/pdf2dcm/commit/db9eae87a48b98a43b5f95884adad0854c7d16ed))

* fix set row and column size from image data

* remove SOPInstanceUID from personalisation fields, add unique ID explicetly. Add instance number
  to force order in multi page pdf conversion

* remove SOPInstanceUID from personalisation fields, add unique ID explicetly. Add instance number
  to force order in multi page pdf conversion.

* method documentation update

* Add optional output path, output prefix. Explicitly set unique SeriesInstanceUID

* Revert "Add optional output path, output prefix. Explicitly set unique SeriesInstanceUID"

This reverts commit 376a3f1d305ad1dfd0746fe106dd803e079d63b0.

* Revert "method documentation update"

This reverts commit a7402a974d596a3065c628fb3d10831d1a2c7f87.

* Revert "remove SOPInstanceUID from personalisation fields, add unique ID explicetly. Add instance
  number to force order in multi page pdf conversion."

This reverts commit 45c5622ddac5905bc2b26e7d2ff3fa1f9e7d80e0.

* Remove SeriesInstanceUID and SOPInstanceUID from personalisation. Set explicitly at series and
  image level respectively. Also add InstanceNumber explicity from pdf page to force correct
  ordering in series

### Build System

- **deps**: Bump gitpython from 3.1.27 to 3.1.30
  ([#39](https://github.com/a-parida12/pdf2dcm/pull/39),
  [`a4825b2`](https://github.com/a-parida12/pdf2dcm/commit/a4825b22c7c0e57e7abb1a8ad50e1b386c370b7a))

* build(deps): bump gitpython from 3.1.27 to 3.1.30

Bumps [gitpython](https://github.com/gitpython-developers/GitPython) from 3.1.27 to 3.1.30. -
  [Release notes](https://github.com/gitpython-developers/GitPython/releases) -
  [Changelog](https://github.com/gitpython-developers/GitPython/blob/main/CHANGES) -
  [Commits](https://github.com/gitpython-developers/GitPython/compare/3.1.27...3.1.30)

--- updated-dependencies: - dependency-name: gitpython dependency-type: indirect

...

Signed-off-by: dependabot[bot] <support@github.com>

* build(deps): updated the poetry

---------

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

Co-authored-by: Abhijeet Parida <abhijeet.parida@tum.de>

- **deps**: Bump pillow from 9.2.0 to 9.3.0 ([#32](https://github.com/a-parida12/pdf2dcm/pull/32),
  [`82c4da0`](https://github.com/a-parida12/pdf2dcm/commit/82c4da0148561e8c40d63ea1e2944b7c489d29fa))

Bumps [pillow](https://github.com/python-pillow/Pillow) from 9.2.0 to 9.3.0. - [Release
  notes](https://github.com/python-pillow/Pillow/releases) -
  [Changelog](https://github.com/python-pillow/Pillow/blob/main/CHANGES.rst) -
  [Commits](https://github.com/python-pillow/Pillow/compare/9.2.0...9.3.0)

--- updated-dependencies: - dependency-name: pillow dependency-type: direct:production

...

Signed-off-by: dependabot[bot] <support@github.com>

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

- **deps**: Bump setuptools from 65.4.1 to 65.5.1
  ([#33](https://github.com/a-parida12/pdf2dcm/pull/33),
  [`57df223`](https://github.com/a-parida12/pdf2dcm/commit/57df22326b83d44efe1c021ae3179257905bac49))

* build(deps): bump setuptools from 65.4.1 to 65.5.1

Bumps [setuptools](https://github.com/pypa/setuptools) from 65.4.1 to 65.5.1. - [Release
  notes](https://github.com/pypa/setuptools/releases) -
  [Changelog](https://github.com/pypa/setuptools/blob/main/CHANGES.rst) -
  [Commits](https://github.com/pypa/setuptools/compare/v65.4.1...v65.5.1)

--- updated-dependencies: - dependency-name: setuptools dependency-type: indirect

...

Signed-off-by: dependabot[bot] <support@github.com>

* CI update the python version (#37) (#38)

ci(pyver): upgrade to 3.8.15

---------

Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

Co-authored-by: Abhijeet Parida <abhijeet.parida@tum.de>

### Continuous Integration

- **release**: Update the checkout code
  ([`b9c0cf9`](https://github.com/a-parida12/pdf2dcm/commit/b9c0cf918fe038d4cd45f483efb4962386f12fbd))

- **release**: Updated semantic releaase ([#43](https://github.com/a-parida12/pdf2dcm/pull/43),
  [`179d7a2`](https://github.com/a-parida12/pdf2dcm/commit/179d7a2f24cf4b01f03195cfbfbc6248b7839ed8))

### Testing

- **pdf2rgb**: Test for repersonalization updated
  ([`bbb465d`](https://github.com/a-parida12/pdf2dcm/commit/bbb465dac2ac24029578811490d1be35f0563312))


## v0.4.0 (2022-10-17)

### Continuous Integration

- **docs**: Poetry install all
  ([`09bd5a9`](https://github.com/a-parida12/pdf2dcm/commit/09bd5a943d3901be8467d53ad43c0ae3c94f3128))

### Features

- **Pdf2RgbSC**: Allow for merging files ([#30](https://github.com/a-parida12/pdf2dcm/pull/30),
  [`7585fc3`](https://github.com/a-parida12/pdf2dcm/commit/7585fc3245cd6fa3e2c0b90a722a5e410324ed48))


## v0.3.0 (2022-10-02)

### Features

- **doc**: Pydoc3 added to workflow
  ([`bc22d5f`](https://github.com/a-parida12/pdf2dcm/commit/bc22d5f280737e72c400789d284b82712406c41e))

Co-authored-by: Troy Kohler <troy.kohler@zalando.de>


## v0.2.1 (2022-06-24)

### Bug Fixes

- **uidgeneration**: Pydicom now generates uid
  ([`51f2ac5`](https://github.com/a-parida12/pdf2dcm/commit/51f2ac5bba4f394e805def77df441953b57a8ef9))

### Testing

- **repersonalisation**: Improved check for uid
  ([`1295fca`](https://github.com/a-parida12/pdf2dcm/commit/1295fcaf2fa30d4c8ab53cc0b861ee86bf3f07c9))


## v0.2.0 (2022-06-09)

### Bug Fixes

- **Pdf2EncapsDCM**: Updated return type in tests
  ([`42db74d`](https://github.com/a-parida12/pdf2dcm/commit/42db74ddcffba3779e0edbf652b1503fa54704cf))

### Build System

- **dependancy**: Added pdf2image
  ([`f8e7492`](https://github.com/a-parida12/pdf2dcm/commit/f8e749251d1cbe3e746362babd5b1f03044ff01f))

### Continuous Integration

- **ci**: Added poppler to ci setup
  ([`53d88cb`](https://github.com/a-parida12/pdf2dcm/commit/53d88cb1305c21f5e9180fcd87f825d1271b48ee))

- **cio**: Added to sudo to install poppler
  ([`db7718a`](https://github.com/a-parida12/pdf2dcm/commit/db7718aa18e75256b6f4fa7f5776c73752d034ca))

### Documentation

- **pdf2encaps**: Added docstring to class init
  ([`9249f39`](https://github.com/a-parida12/pdf2dcm/commit/9249f39e09d3a559ba1d4fa21535f5c56f8788d7))

- **README**: Updated info about poppler setup
  ([`fa28b3c`](https://github.com/a-parida12/pdf2dcm/commit/fa28b3cb03af1eb882e2b74f4fff6249fff1959d))

- **README**: Updated with new instructions
  ([`b457292`](https://github.com/a-parida12/pdf2dcm/commit/b45729272f95b5c02e22b74f1fc113fee61e3721))

### Features

- **Pdf2RgbSC**: Class to implement Pdf2RgbSC
  ([`3bd74cc`](https://github.com/a-parida12/pdf2dcm/commit/3bd74ccc5a4ad8e226592db007d706aca63e8464))

### Refactoring

- **uid**: Added the uid for rgb sc
  ([`93789c3`](https://github.com/a-parida12/pdf2dcm/commit/93789c36c4e1bd94d848a146dbbcebbc81a97ff5))

### Testing

- **repersontest**: Updated the test
  ([`d486804`](https://github.com/a-parida12/pdf2dcm/commit/d4868048552e056bb85c656cc0e5c5928df830eb))

- **rgbSC**: Added tests for the class
  ([`747d104`](https://github.com/a-parida12/pdf2dcm/commit/747d1043a45ced74eef998d6f61408df469ed81c))


## v0.1.2 (2022-05-31)

### Bug Fixes

- **repersonalisation**: Non ui field
  ([`6f40654`](https://github.com/a-parida12/pdf2dcm/commit/6f40654cc53306a958864ea6d52928d1c6ba9bf9))

- **repersonalise**: Uid missing
  ([`9ac0244`](https://github.com/a-parida12/pdf2dcm/commit/9ac02444a4ebf27bfd63bd56abc2fe202db3f104))

### Continuous Integration

- **codeCoverage**: Adding Umbrella Code Cov ([#15](https://github.com/a-parida12/pdf2dcm/pull/15),
  [`d95ff7e`](https://github.com/a-parida12/pdf2dcm/commit/d95ff7e4c651db8cb7348460df2308172df72993))

* feat(codecov): umbrella to generate percentage

* ci(release): update to new release action

### Documentation

- **README**: Updated the badges
  ([`29f77a0`](https://github.com/a-parida12/pdf2dcm/commit/29f77a05ab508317a64b828d3a08ab1e274b2689))

* feat(codecov): umbrella to generate percentage

* ci(release): update to new release action

* docs(README): updated the badges


## v0.1.1 (2022-04-11)

### Bug Fixes

- **link**: Fixed the links again ([#13](https://github.com/a-parida12/pdf2dcm/pull/13),
  [`cc12381`](https://github.com/a-parida12/pdf2dcm/commit/cc123817085712146014b00eda7e174d29a04be7))

- **links**: Updated badge links for the readme
  ([`509925b`](https://github.com/a-parida12/pdf2dcm/commit/509925ba84d0286deeb051e63b1b5e8ccf76c11b))

closes #11

### Build System

- **poetry-toml**: Updated incorrect path
  ([`8277de2`](https://github.com/a-parida12/pdf2dcm/commit/8277de246be2656ac313dedc7662aee565a3df28))

- **pypi-toml**: Updated branch name ([#10](https://github.com/a-parida12/pdf2dcm/pull/10),
  [`205249f`](https://github.com/a-parida12/pdf2dcm/commit/205249fe5b3b7e16b0a615eda911421b672ec206))

### Code Style

- **README**: Added additional badges
  ([`c30f8b8`](https://github.com/a-parida12/pdf2dcm/commit/c30f8b8d70f541a2e9bfa8225ab3e441ca1f341b))

### Continuous Integration

- **ci-files**: Update the configuration
  ([`8b2a837`](https://github.com/a-parida12/pdf2dcm/commit/8b2a837250851b344263fe93b684c27309ba6a29))

- **release**: Actions based release on pypi
  ([`e0eafea`](https://github.com/a-parida12/pdf2dcm/commit/e0eafeabbfc1ab1a67e7ae6c4a086ce06aabd228))

- **release-schedule**: Release on push main branch only
  ([`0c56be8`](https://github.com/a-parida12/pdf2dcm/commit/0c56be832f3330c0efd2f4f5dfa05f84446700f7))

- **testing**: Testing on github actions
  ([`365976c`](https://github.com/a-parida12/pdf2dcm/commit/365976c21ac5ad6334cf0a70f62ff99322e36dcc))

on push test

- **workflow-location**: Updated the yml location
  ([`7276c4f`](https://github.com/a-parida12/pdf2dcm/commit/7276c4f4f5d405651848e95aff27e22f1249c172))

### Documentation

- **README**: Spell error fixed
  ([`1f114e6`](https://github.com/a-parida12/pdf2dcm/commit/1f114e6eede37c6f5b0e53cb7bf7698ffcca56fe))

- **README-toml**: Added extra information
  ([`4f32b56`](https://github.com/a-parida12/pdf2dcm/commit/4f32b562cd1c18f967fadee441a94953eaef571a))

### Features

- **pdf-encaps**: Structure added to the class
  ([`5f83a67`](https://github.com/a-parida12/pdf2dcm/commit/5f83a67a925f417a6fa82419b4a5e51341e251f7))

- **Pdf2EncapsDCM**: Completed implementation of the module
  ([`d833435`](https://github.com/a-parida12/pdf2dcm/commit/d8334357f78c2e0dd4f20f4dc23daf4aae15d409))

testing also implemented

closes #2

### Refactoring

- **basic-preamble-of-the-repo**: Added it for the pdf2dicom project
  ([`f5a8116`](https://github.com/a-parida12/pdf2dcm/commit/f5a8116174702d11fde337f05ddad97d7f264463))

### Testing

- **base-coverter**: Test functions of base converter
  ([`2f49122`](https://github.com/a-parida12/pdf2dcm/commit/2f49122da138999c23f00f5a1d949baaf02db8d9))

- **pdf2dcm-utils**: Added tests for the utils
  ([`fe9c9b9`](https://github.com/a-parida12/pdf2dcm/commit/fe9c9b9cb5c897558191646daf68fd444f7afb40))
