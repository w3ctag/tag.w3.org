---
layout: page
title: TAG members over time
lead: From 2001 to present
---

This is a timeline of all TAG members and their terms,
from the initial group in 2001 to the present.
The data was pieced together from various [references](#references),
which are listed below, but may still contain inaccuracies.
Found a mistake? [Correct it with a pull request!](https://github.com/w3ctag/tag.w3.org/blob/main/_data/members.json)

<link rel="stylesheet" href="/history/members.css">

{%- assign minYear = 2001 -%}
{%- capture years %}{{site.data.members.maxYear | minus: minYear | plus: 1}}{% endcapture -%}

<table id="membersList" style="--minYear: {{minYear}}; --years: {{years}}">
  <thead class="years">
    <tr>
      <th>Name</th>
      {% for year in (minYear..site.data.members.maxYear) -%}
        <th>{{year}}</th>
      {% endfor -%}
    </tr>
  </thead>
  {% for member in site.data.members.members -%}
    <tr>
      <th class="name" scope="row">{{member.name}}</th>
      <td class="terms" colspan="{{years}}">
        {% for term in member.term -%}
        {%- capture start %}{{term.start|date:"%b %-d, %Y"}}{% endcapture -%}
        {%- capture end %}{{term.end|date:"%b %-d, %Y"}}{% endcapture -%}
        <div class="term {{term.type}} {%if term.resigned%}resigned{%endif%}"
            title="{{term.type}}, {{start}} &ndash; {{end}}{%if term.note%}; {{term.note}}{%endif%}"
          style="--sy:{{term.start|date:"%Y"}}; --sm:{{term.start|date:"%-m"}}; --sd:{{term.start|date:"%-d"}}; --ey:{{term.end|date:"%Y"}}; --em:{{term.end|date:"%-m"}}; --ed:{{term.end|date:"%-d"}}">
              {{start|remove: "Feb 1, "}}&ndash;{{end|remove:"Jan 31, "}}
        </div>
        {% endfor -%}
      </td>
    </tr>
  {% endfor -%}
</table>
## References

### TAG Election Results

- [News Release: World Wide Web Consortium Forms Technical Architecture Group (2001)](https://lists.w3.org/Archives/Public/www-tag/2001Dec/0003)
- [Announcement: W3C Announces Technical Architecture Group (TAG) Results (2001)](https://lists.w3.org/Archives/Member/tag/2001Dec/0000) *(Member-only)*
- [TAG election results (Dec 2001)](https://lists.w3.org/Archives/Member/w3c-ac-members/2001OctDec/0034.html) *(Member-only)*
- [TAG election results (Jan 2003)](https://lists.w3.org/Archives/Public/www-tag/2003Jan/0420)
- [TAG election results (Jan 2004)](https://lists.w3.org/Archives/Public/www-tag/2004Jan/0075.html)
- [TAG election results (Jan 2005)](https://lists.w3.org/Archives/Member/w3c-ac-members/2005JanMar/0015.html) *(Member-only)*
- [TAG election results (Jan 2006)](https://lists.w3.org/Archives/Member/w3c-ac-members/2006JanMar/0003.html) *(Member-only)*
- [TAG election results (Jan 2007)](https://lists.w3.org/Archives/Member/w3c-ac-members/2007JanMar/0012.html) *(Member-only)*
- [TAG election results (Jan 2008)](https://lists.w3.org/Archives/Member/w3c-ac-members/2008JanMar/0020.html) *(Member-only)*
- [TAG election results (Jan 2009)](https://lists.w3.org/Archives/Member/w3c-ac-members/2009JanMar/0003.html) *(Member-only)*
- [TAG election results (Jan 2010)](https://www.w3.org/News/2010#entry-8694)
- [TAG election results (Dec 2010 — no actual election)](https://lists.w3.org/Archives/Member/w3c-ac-members/2010OctDec/0050.html) *(Member-only)*
- [TAG election results (Jan 2012)](https://www.w3.org/News/2012#entry-9316)
- [TAG election results (Jan 2013)](https://www.w3.org/News/2013#entry-9677)
- [TAG special election results (Jul 2013)](https://lists.w3.org/Archives/Public/www-tag/2013Jul/0059.html)
- [TAG election results (Jan 2014)](https://www.w3.org/blog/news/archives/3570)
- [TAG special election results (Sep 2014)](https://lists.w3.org/Archives/Public/www-tag/2014Sep/0000.html)
- [TAG election results (Jan 2015)](https://www.w3.org/blog/news/archives/4304)
- [TAG special election results (May 2015)](https://lists.w3.org/Archives/Member/w3c-ac-members/2015AprJun/0027.html) *(Member-only)*
- [TAG election results (Jan 2016)](https://www.w3.org/blog/news/archives/5266)
- [TAG election results (Dec 2016)](https://www.w3.org/blog/news/archives/5996)
- [TAG election results (Jan 2018)](https://www.w3.org/blog/news/archives/6772)
- [TAG election results (Jan 2019)](https://lists.w3.org/Archives/Member/w3c-ac-members/2019JanMar/0001.html) *(Member-only)*
- [TAG election results (Jan 2020)](https://www.w3.org/blog/news/archives/8231)
- [TAG election results (Jan 2021)](https://www.w3.org/blog/news/archives/8846)
- [TAG election results (Jan 2022)](https://www.w3.org/blog/news/archives/9377)
- [TAG election results (Dec 2022)](https://www.w3.org/news/2022/w3c-advisory-committee-elects-technical-architecture-group-11/)
- [TAG election results (Dec 2023)](https://www.w3.org/news/2023/w3c-advisory-committee-elects-technical-architecture-group/)
- [Detailed TAG election results (Dec 2023)](https://lists.w3.org/Archives/Member/w3c-ac-members/2023OctDec/0059.html) *(Member-only)*
- [TAG election results (Dec 2024)](https://www.w3.org/news/2024/w3c-advisory-committee-elects-technical-architecture-group/)
- [TAG election results (Nov 2025)](https://www.w3.org/news/2025/w3c-advisory-committee-elects-technical-architecture-group/)
- [TAG election results (Dec 2026)](https://www.w3.org/news/2026/w3c-advisory-committee-elects-technical-architecture-group/)

### Director appointments

- [News Release: World Wide Web Consortium Forms Technical Architecture Group (2001)](https://lists.w3.org/Archives/Public/www-tag/2001Dec/0003)
- [Director appointment (Dec 2003)](https://lists.w3.org/Archives/Member/w3c-ac-members/2003OctDec/0038.html) *(Member-only)*
- [Vincent Quint Appointed to TAG (Dec 2004)](https://lists.w3.org/Archives/Member/w3c-ac-members/2004OctDec/0045.html) *(Member-only)*
- [Director appointments (Nov 2005)](https://lists.w3.org/Archives/Member/w3c-ac-members/2005OctDec/0023.html) *(Member-only)*
- [Stuart Williams appointed to TAG (Nov 2006)](https://lists.w3.org/Archives/Member/w3c-ac-members/2006OctDec/0049.html) *(Member-only)*
- [TAG Appointments (Nov 2007)](https://lists.w3.org/Archives/Member/w3c-ac-members/2007OctDec/0031.html) *(Member-only)*
- [Jeni Tennison appointed to the TAG (Mar 2011)](https://lists.w3.org/Archives/Public/www-tag/2011Mar/0039.html) ([Member-only version](https://lists.w3.org/Archives/Member/w3c-ac-members/2011JanMar/0048.html))
- [Appointments and Chair Announcements for the TAG (May 2013)](https://lists.w3.org/Archives/Member/w3c-ac-members/2013AprJun/0026.html) *(Member-only)*
- [Hadley Beeman appointed to the TAG (Apr 2015)](https://lists.w3.org/Archives/Member/w3c-ac-members/2015AprJun/0010.html) *(Member-only)*
- [Dan Appelquist re-appointed to the TAG (Jun 2015)](https://lists.w3.org/Archives/Member/w3c-ac-members/2015AprJun/0059.html) *(Member-only)*
- [Dan Appelquist and Peter Linss re-appointed to the TAG (Dec 2015)](https://lists.w3.org/Archives/Member/w3c-ac-members/2015OctDec/0038.html) *(Member-only)*
- [Hadley Beeman re-appointed to the TAG (Jan 2017)](https://lists.w3.org/Archives/Public/www-tag/2017Jan/0004.html)
- [Dan Appelquist and Peter Linss re-appointed to the TAG (Dec 2017)](https://lists.w3.org/Archives/Member/w3c-ac-members/2017OctDec/0042.html) *(Member-only)*
- [Hadley Beeman re-appointed to the TAG (Dec 2018)](https://lists.w3.org/Archives/Member/w3c-ac-members/2018OctDec/0052.html) *(Member-only)*
- [Dan Appelquist and Peter Linss re-appointed to the TAG (Nov 2019)](https://lists.w3.org/Archives/Member/w3c-ac-members/2019OctDec/0022.html) *(Member-only)*
- [Hadley Beeman re-appointed to the TAG (Nov 2020)](https://lists.w3.org/Archives/Member/w3c-ac-members/2020OctDec/0016.html) *(Member-only)*
- [Dan Appelquist and Peter Linss re-appointed to the TAG (Oct 2021)](https://lists.w3.org/Archives/Member/w3c-ac-members/2021OctDec/0013.html) *(Member-only)*
- [Hadley Beeman re-appointed to the TAG (Oct 2022)](https://lists.w3.org/Archives/Member/w3c-ac-members/2022OctDec/0003.html) *(Member-only)*

### W3C Team appointments
- [W3C Team appointments to the TAG ratified (July 2024)](https://www.w3.org/news/2024/w3c-team-appointments-to-the-tag-ratified/)
- [W3C Team appointment to the TAG ratified (January 2025)](https://www.w3.org/news/2025/w3c-team-appointment-to-the-tag-ratified/)
- [W3C Team appointment to the TAG ratified (February 2026)](https://www.w3.org/news/2026/w3c-team-appointment-to-the-tag/)
- [Second W3C Team appointment to the TAG (February 2026)](https://www.w3.org/news/2026/second-w3c-team-appointment-to-the-tag/)

### Archived TAG pages

For names and terms that could not be determined from the announcements above.

- [Archived TAG page (Jun 2003)](http://web.archive.org/web/20030622122300/http://www.w3.org/2001/tag/)
- [Archived TAG page (Jun 2005)](http://web.archive.org/web/20050611075737/https://www.w3.org/2001/tag/)
- [Archived TAG page (Apr 2011)](http://web.archive.org/web/20110412194435/http://www.w3.org/2001/tag/)
- [Archived TAG page (Sep 2013)](http://web.archive.org/web/20130921125441/http://www.w3.org/2001/tag/)

### Other

- [Tim Bray on his 2004 resignation](https://lists.w3.org/Archives/Public/www-tag/2014Jun/0070.html)
- [The Upcoming TAG By-Election (Jul 2013)](https://www.w3.org/blog/2013/07/the-upcoming-tag-by-election/)
- [W3C Opens Technical Architecture Group (TAG) Special Election (Mar 2018)](https://www.w3.org/blog/news/archives/6871)
- [In Memoriam: Mario Jeckle](https://lists.w3.org/Archives/Member/w3c-ac-members/2004AprJun/0053.html)
- [Forced Resignation](https://lists.w3.org/Archives/Public/www-tag/2014Jun/0055.html) and [Re: Forced Resignation](https://lists.w3.org/Archives/Public/www-tag/2014Jun/0057.html)
