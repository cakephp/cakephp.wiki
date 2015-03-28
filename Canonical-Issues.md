Some problems that are observed by users are not bugs but expected behavior, or the consequence of incorrect config. This page lists a few issues the team use to find "the canonical issue" and optional notes to make dealing with repeat-issues easier/faster.

## Database field quoting

Auto-quoting is _off_ by default.

* Canonical Duplicate: https://github.com/cakephp/cakephp/issues/4028
* Docs: http://book.cakephp.org/3.0/en/orm/database-basics.html#identifier-quoting

## Translated strings and single-quotes

A single quote is the escape character.

* Canonical Duplicate: https://github.com/cakephp/cakephp/issues/6145