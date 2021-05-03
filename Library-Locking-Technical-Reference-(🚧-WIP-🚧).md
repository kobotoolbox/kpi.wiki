## Overview

Currently, only locking set within the XLSForm itself is supported, but will be incorporated into the form-builder at some point in the future.

## Restrictions

There are three levels of restrictions that can be set:
1. [Question](#question-level-restrictions), 
2. [Group](#group-level-restrictions), and 
3. [Form](#form-level-restrictions)

> Note that the restriction name, such as `choice_add` below, [is predefined](https://github.com/kobotoolbox/formpack/pull/238/files?file-filters%5B%5D=.py#diff-1aa08b99a58a277e2c4ddfb29a24c11134e0812bc89bb5606e2fd601dce6ff6aR116-R147) and only the restrictions listed below are valid options.

### Question-level Restrictions

Name | Description
--- | ---
choice_add | Add choice to question
choice_delete | Remove choice from question
choice_edit | Edit choice labels
choice_order_edit | Change choice order
question_delete | Delete question
question_label_edit | Edit question labels
question_settings_edit | Edit question settings
question_skip_logic_edit | Edit skip logic
question_validation_edit | Edit validation

### Group-level Restrictions

Name | Description
--- | ---
group_delete | Delete entire group
group_split | Split group
group_label_edit | Edit group labels
group_question_add | Add question to group
group_question_delete | Remove question from group
group_question_order_edit | Change question order within group
group_settings_edit | Edit group settings
group_skip_logic_edit | Edit skip logic

### Form-level Restrictions

Name | Description
--- | ---
form_replace | Replace whole form
group_add | Add group
question_add | Add question
question_order_edit | Change question order
translations_add | Manage translations
form_appearance | Form appearance
form_meta_edit | Edit form meta questions

Additionally, there is a Boolean that can set in the `settings` sheet that will render the survey completely locked: 

### `settings`

| kobo--lock_all |
|----------------|
| true           |

The accepted strings for the value of `kobo--lock_all` are the same as in the `survey` sheet that [pyxform supports](https://github.com/XLSForm/pyxform/blob/43ea039250f44cff23b3ad10740fca54dfa12383/pyxform/aliases.py#L127-L142). No error will be thrown if an invalid string is used, only the form will not function as intended from the user's perspective.

## XLSForm Configuration

There are three sheets where locking profiles are defined and set: `survey`, `settings` and `kobo--locking-profiles`. The sheet of `kobo--locking-profiles` is not officially supported by [pyxform](https://github.com/XLSForm/pyxform) and is KoBoToolbox-specific, handled in [FormPack](https://github.com/kobotoolbox/formpack/pull/238/files?file-filters%5B%5D=.py#diff-f57f6fb770f92cab2c8dee56f56aa6ae4a3da963caec75e02cc50ea26d67ab11R18-R79).

From within the `kobo--locking-profiles` sheet, all the "locking profiles" are defined in matrix structure, using the keyword "locked" to set a specific locking "restriction" to locked for a specific "profile". For example:

### `kobo--locking-profiles`

> Define the profiles and assign them restrictions

| restriction       | profile_1 | profile_2 | profile_3 |
|-------------------|-----------|-----------|-----------|
| choice_add        | locked    |           |           |
| choice_delete     |           | locked    |           |
| choice_label_edit | locked    |           |           |
| choice_order_edit | locked    | locked    |           |
| form_appearance   |           |           | locked    |

### `settings`

> Set form-level restrictions and `kobo--lock_all` Boolean

| kobo--locking-profile | kobo--lock_all |
|-----------------------|----------------|
| profile_3             | false          |

### `survey`

> Set question and group-level restrictions

| type       | name    | kobo--locking-profile |
|------------|---------|-----------------------|
| select_one | country | profile_1             |
| select_one | city    | profile_2             |

### Form Validation

The following cases will currently throw a `FormPackLibraryLockingError`:
- If a locking profile name (column header in the `kobo--locking-profiles` sheet) is "locked" (the same as the locking keyword): This is not a necessary requirement from the backend, but more just to prevent confusion in the UX of the XLSForm ([ref](https://github.com/kobotoolbox/formpack/pull/238/files?file-filters%5B%5D=.py#diff-f57f6fb770f92cab2c8dee56f56aa6ae4a3da963caec75e02cc50ea26d67ab11R172-R175))
- If a restriction is listed in the `kobo--locking-profiles` `restriction` column that is invalid (not in the list of predefined restrictions) ([ref](https://github.com/kobotoolbox/formpack/pull/238/files?file-filters%5B%5D=.py#diff-f57f6fb770f92cab2c8dee56f56aa6ae4a3da963caec75e02cc50ea26d67ab11R71-R74))
- If there is a sheet called `kobo--locking-profiles` but no `restriction` column ([ref](https://github.com/kobotoolbox/formpack/pull/238/files?file-filters%5B%5D=.py#diff-f57f6fb770f92cab2c8dee56f56aa6ae4a3da963caec75e02cc50ea26d67ab11R158-R161))
- If no locking profiles are defined (column headers in the `kobo--locking-profiles` sheet) ([ref](https://github.com/kobotoolbox/formpack/pull/238/files?file-filters%5B%5D=.py#diff-f57f6fb770f92cab2c8dee56f56aa6ae4a3da963caec75e02cc50ea26d67ab11R167-R170))

Validation of the XLSForm library locking features will be expanded [in the future](https://github.com/kobotoolbox/kpi/projects/4#card-59636299).

### Caveats

In some spreadsheet editors, two single dashes (--) are automatically converted to an m-dash (—), therefore making it difficult to type `kobo--` into a cell. The [backend handles this gracefully](https://github.com/kobotoolbox/formpack/pull/238/files?file-filters%5B%5D=.py#diff-6573a09c489c0f4e13378058c131b10529a9ea0f401ffee216944eab369a95adR208-R217) and converts all instances of n- and m-dashes into two single dashes. Therefore an XLSForm with the sheet name of "kobo—locking-profiles" will be converted to "kobo--locking-profiles" and similarly for the column headers. When the form is exported from the UI, the new double-dash will be exported and therefore the original and exported XLSForms will not be identical.

## JSON Representation

There are two attributes of the asset where locking information can be accessed and modified: `asset.summary` and `asset.content`. 

In the summary, the following two Boolean attributes describe an overview of the form's locking structure:
- `lock_all`, and
- `lock_any`

If `kobo--locking-profile` is a column name in the `survey` sheet, it will also be listed in the `asset.summary.columns` array.

The [logic](https://github.com/kobotoolbox/kpi/pull/3082/files#diff-527a6215d93dbd35938e13897c85c1f17cd50c19f3d9379925551de4671da71bR61-R76) by which each of those Booleans are set is as follows:
- `lock_all` is `True` _only_ if `kobo--lock_all` is set to `True` in the `settings` sheet, otherwise it is `False`
- `lock_any` is set to `True` if any of the following cases are true:
  - `lock_all` is `True`,
  - A `kobo--locking-profile` is set in the `settings` sheet, or
  - A `kobo--locking-profile` is set in the `survey` sheet

In the example above, the following will be present in the `asset.summary`:
```
{
  ...,
  "columns": [
    ...,
    "kobo--locking-profile"
  ],
  "lock_all": false,
  "lock_any": true,
  ...
}
```

In the content, an attribute of `content.restrictions` exists as an array of JSON objects with the following structure:
```json
[
  {
    "name": "profile_1",
    "restrictions": [
      "choice_add",
      "choice_label_edit",
      "choice_order_edit",
    ]
  }
]
```
In `content.settings`, the following will be present in a JSON object:
```json
{
  "kobo--locking-profile": "profile_3",
  "kobo--lock_all": false
}
```
And finally in `content.survey`, each question that has been assigned a locking profile will have an attribute as follows:
```json
[
  {
    "name": "country",
    "type": "select_one",
    "kobo--locking-profile": "profile_1"
  },
  {
    "name": "city",
    "type": "select_one",
    "kobo--locking-profile": "profile_2"
  }
]
```

## Locking Profiles and Asset Types

Of the four asset types (`asset`, `template`, question` and `block`), only `template`s and `survey`s handle library locking features and the locks are enforced _only_ on surveys. Practically, this means the following:

Assume an XLSForm containing valid locking features is imported:
- If imported as a `block` (imported through the Library section), then all traces of locking are excluded and/or stripped from the asset. This results in a `block` asset that will be equivalent to a form uploaded without any locking features included
- If imported as a `survey` (imported through the Projects section) or `template` (not yet supported) then all locks are intact.
  - If, from within the form-builder: 
    - a question is added to the library, then all locks are stripped from the new `question` asset
    - a group of questions is added to the library as a `block` (not yet support), then all locks are stripped
  - If a `template` is created _from_ the locked `survey` asset, then that `template` will inherit all the locks the `survey` had,
  - If a `survey` is created _from_ a locked `template`, the survey will inherit all the locks that the `template` had

| Original Asset Type | Process                 | Resulting Asset's Status |
|---------------------|-------------------------|--------------------------|
| `survey`            | -                       | locked                   |
| `survey`            | `survey` to `template`  | locked                   |
| `survey`            | `survey` to `question`  | not locked               |
| `survey`            | `survey` to `block`     | not locked               |
| `template`          | -                       | locked                   |
| `template`          | `template` to `survey`  | locked                   |
| `template`          | `template` to `question`| not locked               |
| `template`          | `template` to `block`   | not locked               |
| `block`             | -                       | not locked               |
| `block`             | import to `survey`      | not locked               |
| `block`             | import to `template`    | not locked               |
| `block`             | `block` to `question`   | not locked               |
| `question`          | -                       | not locked               |
| `question`          | import to `survey`      | not locked               |
| `question`          | import to `template`    | not locked               |
| `question`          | `question` to `block`   | not locked               |


### Uploading Locked XLSForms

## UI/UX Behaviour With Locking
