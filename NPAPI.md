Netscape Plugin Application Programming Interface (NPAPI) is legacy API for web-browser plug-ins ([wikipedia](https://en.wikipedia.org/wiki/NPAPI)).

Browsers are progressively deprecating, or especifically blocking, plugins using NPAPI in order to force web ecosystem to use HTML5-native approaches.

Some services like Netflix are not standard-friendly (or even linux-friendly) at all, so a growing number of browsers have crippled Netflix features (like restricting resolution to 720p) or are just incompatible.


| | **Firefox** | **Firefox ESR** | **Chrome** | **Opera** | **Webkit<br>(midori, epiphany, netflix-browser)** |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **Blocking<br>version** | 52<sup>1</sup><br>Feb 2017 | 52.8<sup>2</sup><br>May 2018 | 43<sup>3</sup><br> Apr 2015| 37<br>May 2016 | unknown |

1. Firefox still supports Flash NPAPI plugin.
2. By roadmap at 2017.03.09.
3. NPAPI could be enabled on **about:flags** until 45 (September 2015).

More info:
* https://www.mozilla.org/en-US/firefox/52.0/releasenotes/#note-786886
* https://support.mozilla.org/t5/Firefox/What-is-the-latest-version-of-Firefox-ESR-that-will-support-Java/td-p/1355062
* https://en.wikipedia.org/wiki/Google_Chrome_version_history