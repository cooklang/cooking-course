# Cooking a lesson for the course

Every lesson here was written from sources, and nobody has cooked it yet. The course needs
people to cook the lessons, say what really happened, and send a photo of the result.
That is the main way to contribute.

A lesson is marked `tested` after **two different people** have cooked it and their
changes are merged.

## The short version

1. **Pick a lesson** that has fewer than two claims.
2. **Claim it** by opening a "Cook a lesson" issue.
3. **Cook it** within two weeks, following the lesson as written. Take notes and a photo.
4. **Open a pull request** with your photo, your fixes to the lesson, and your report.

## 1. Pick a lesson

Look at the [open and finished claims](https://github.com/cooklang/cooking-course/issues?q=is%3Aissue+label%3Aclaim) before
you choose. Claim titles start with the lesson number, so you can search for one, for
example [`1.1`](https://github.com/cooklang/cooking-course/issues?q=is%3Aissue+label%3Aclaim+in%3Atitle+%221.1%22).

A lesson is free if it has **fewer than two claims**. Count open claims and claims closed
as completed. Claims closed as "not planned" have lapsed, so they don't count.

If it's your first time, start with module 0 (Basics). Those are the plain versions, and
they're cheap to cook.

Some lessons are cooked below the official food-safety figures on purpose: the salmon, the
soft-boiled eggs, the French omelette, the mayonnaise and the carbonara. Each one has a
`Safety:` note. Read it before you claim the lesson.

## 2. Claim it

Open a [Cook a lesson](https://github.com/cooklang/cooking-course/issues/new?template=cook-a-lesson.yml) issue and pick the
lesson from the list. One lesson per issue. Claim a second lesson only after you've
finished the first.

A claim lasts **two weeks**. If there is no pull request and no word from you by then, the
claim is closed as "not planned" and the lesson is free again. If you need more time,
comment on the issue.

## 3. Cook it

Cook the lesson **as written**, even where you would normally do it differently. The test
is whether the words work for someone who follows them. While you cook, write down:

- **Times that were off**, and by how much. Say what you cooked on (gas, electric,
  induction; fan or conventional oven) when it matters.
- **Amounts that looked wrong**, such as too much liquid or too little salt.
- **Cues you couldn't see.** If a step says "until the skin releases on its own", did it?
- **Where you had to guess.**
- **Whether the notes explained the technique.** Could you cook this again without the
  recipe?

Take a photo of the finished dish (see [Photos](#photos)).

## 4. Open a pull request

Your pull request changes the lesson's folder. It can include:

- **Your photo**, if the lesson has none yet. Name it after the lesson, with `.jpg`:
  `1 Heat in a pan/1 Crispy chicken thighs.jpg`. If the lesson already has a photo, you
  can add yours as `<lesson name> 2.jpg`, and the maintainer keeps one.
- **Your fixes to the `.cook` file**: times, amounts and cues, changed to what you found.
  Change what you saw yourself. If a `Science:` note looks wrong, say so in the pull
  request and don't edit the note: those notes rely on cited sources.
- **Your name in the front matter**, if you want credit. Add your GitHub username to a
  `cooked_by` list:

  ```yaml
  status: draft
  cooked_by: [your-username]
  ```

  If someone is already listed, add yourself to the same list. Leave `status` alone: the
  maintainer changes it.

The pull request form asks for your report. Write `Closes #<your claim number>` in it.

**You don't need git.** On GitHub, open the lesson's folder, choose **Add file → Upload
files**, add your photo, and pick "Create a new branch and start a pull request". To edit
the lesson, open the `.cook` file and click the pencil icon. GitHub makes the fork for you.

**Can't open a pull request?** File a
[test cook report](https://github.com/cooklang/cooking-course/issues/new?template=test-cook-report.yml) and attach your photo
there. The maintainer will turn it into a pull request.

## Photos

- **The finished dish**, plated or in the pan. Daylight is best. No flash.
- **Landscape**, at least 1200 pixels wide, JPEG, under 2 MB.
- **You took it yourself.** Not a photo from the internet or from someone else.
- **No faces and no one else's private things.** Hands are fine.
- **Remove the location.** Phone photos often store where they were taken. On iPhone, tap
  **Options** in the share sheet and turn off **Location**. On Android, turn off location
  in the camera settings before you take the photo, or remove it in the photo's details.
  The maintainer checks before merging.

## Licence of what you send

The course is published under [CC BY 4.0](LICENSE). By opening a pull request or a report
with a photo, text or changes, you confirm two things:

- **You made it.** You took the photo and wrote the text yourself, or you have the right
  to share it.
- **You license it under CC BY 4.0.** Anyone may share and adapt it, including
  commercially, as long as they give credit.

Credit for a lesson goes to everyone in its `cooked_by` list, plus the photo's author
where one is named. If you'd rather not be named, leave yourself out of `cooked_by`. Your
contribution is still licensed under CC BY 4.0. It just carries no name.

Don't add links to videos you didn't make unless the lesson asks for one in a `Watch:`
note. Linked videos belong to their owners, and this licence doesn't cover them.

## Other contributions

Corrections to a source, a dead link, or an error in a `Science:` note are welcome as an
issue or a pull request. Please cite the source you checked. New lessons and new dishes
aren't open for contributions yet.
