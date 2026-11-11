# Works with

fetchwright works on its own. These are the plugins it hands work to or takes work from, and why each pair is worth installing together.

## everscout

Repository: https://github.com/m4bwav/everscout

everscout watches subjects over time; fetchwright reads the pages it cannot. A beat source marked `via: fetchwright` goes through fetchwright's reader. The one thing fetchwright cannot read, login-walled Discord, it routes back to everscout's bot reader. Use both when you scan Reddit or other hard-to-fetch sites on a schedule.

## tokenwright

Repository: https://github.com/m4bwav/tokenwright

Token-saving tips often surface first in Reddit threads that search engines index poorly. tokenwright's refresh reads them through fetchwright. Use both if you want those refreshes to hear from the community as well as the docs.

## madnesswright

Repository: https://github.com/m4bwav/madnesswright

Checking Project Nexus Workshop and Steam pages needs spaced, polite fetches, so madnesswright hands those reads to fetchwright. Use both when modding work depends on what Steam pages say.
