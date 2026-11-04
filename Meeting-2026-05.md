# Gluon Meetup 2026-05

20.10.2026 - 20:00 CEST - mumble.freifunk.net

Notes from Last Meetup: [Meeting-2026-04](https://github.com/freifunk-gluon/gluon/wiki/Meeting-2026-04)

## Attendees
- [ :bust_in_silhouette: maurerle]
- [ :bust_in_silhouette: tomh]
- [ :bust_in_silhouette: mkg20001]
- [ :bust_in_silhouette: Emil]
- [ :bust_in_silhouette: Adorfer] (early only)
- [ :bust_in_silhouette: djfe]
- [ :bust_in_silhouette: marcel-ffen]
- [ :bust_in_silhouette: rotanid]
- [ :bust_in_silhouette: T_X]
- [ :bust_in_silhouette: grische] (late)

## Topics

- [ :bust_in_silhouette: maurerle] unblock v2026.1.x
    - https://github.com/freifunk-gluon/gluon/pull/3832
- [ :bust_in_silhouette: maurerle] v2026.1.x release planning
    - https://github.com/freifunk-gluon/gluon/milestone/25
    - release notes
    - First release was often not that easy to handle in the history
    - Discussion about how much confidence there should be until there is a Release
        - Possibility about more testing: https://github.com/aparcar/openwrt-tests
    - Idea to do a pre-release which is announced on Matrix/Forum with a tag
    - This is created on a v2026.1.x branch with a v2026.1.0-rc1 tag
    - The time schedule is not fixed but a rough idea:
        - after finishing the blockers, publish release-candidate (like a previous .0 releases)
        - after about 1 month of public testing, do a v2026.1.0
- [ :bust_in_silhouette: maurerle] Decision about LLM tool usage on PRs
    - context: previous discussion in https://github.com/freifunk-gluon/gluon/wiki/Meeting-2026-04
    - suggestion: stick with Linux project - see LLMs as a tool, authorship must be human
        - also for AI reviews
    - Debian Outcome: [Option 5 "Responsible Use of Generative AI"](https://www.debian.org/vote/2026/vote_002#outcome)
    - Transparency is important
        - Co-Authored-By should only be assigned to humans, preferred Assisted-By: LLM (no advertisement)
        - https://www.phoronix.com/news/Linux-Dropping-Assisted-By-Req ?
            - an LWN article about the discussion at LPC going to become public tomorrow: https://lwn.net/Articles/1099594/
    - no "Claude-Session:" or similar stuff in commit messages
    - a human must always be involved in the review process
    - the review process of PRs must involve a human reading before commenting
    - arguable, was discussed without a result:
        - always fully review any LLM output (code, LLM-reviews and any other LLM generated output) before submitting
    - discussed: trigger-able on-demand to help people review their own PRs
    - discussed: more tests, like more CI tests or even tests on physical testbeds, to restrict LLM output
- talk about latest PRs/issues
    - marked some as release-relevant
- Next Meetup: 15.12.2026 20:00 CET
    - there also will be people at Congress, but those Meetings/Meetups have a different purpose