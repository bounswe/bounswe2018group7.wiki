# Sequence Diagram 1: Make a Comment
**Actor:** User

**Preconditions:** 
  * There is a Memory Post to be commented.

**Actions:**
  * Clicks the comment section on a memory post.
  * Writes some text on the comment section.
  * Clicks `post comment` button.

<a href = "https://www.draw.io/?lightbox=1&target=blank&highlight=0000ff&layers=1&nav=1&title=se7en-Create_Comment.xml#R7Vrvb6M2GP5rIm0fWgEGQj4mJL2b1NtO7Z1u%2B1Q54BCrBjPjtOn%2B%2BtlggsEkTVrSW9VFOh1%2B7dc2z%2FP%2BsukIhOn2E4P5%2BguNERk5VrwdgfnIcWwAAvGflDxVEs9WgoThWA1qBLf4H6SElpJucIyK1kBOKeE4bwsjmmUo4i0ZZIw%2BtoetKGmvmsNErWg1gtsIEmQM%2B4Fjvq6kgaeN%2Foxwsq5Xti3Vs4TRfcLoJlPrjRywKn9VdwrrudT4Yg1j%2BqiJwGIEQkYpr57SbYiIxLaGrdK72tO72zdDGT9GQdHyAMlGvXpI01QqV9vjTzUkYqe5fNyk5BqvEMGZaM1yxHCKOGKihyjx10Y2e1xjjm5zGEnVR2EsQrbmKREtWzwK%2FjgUKmzXJgTmBV6Wq1pCwlC0YQV%2BQDeoqMxESumGy5XCHf1SaL67guMBMY62mkhh8QlRsU%2F2JIbUvRaoVJTd2mPVfmysYMf1WrMAAJQQKstLdnM36IsHRcAe9iyDDYMGDbyc4oyXy3mzkTfvsEEZX9OEZpDofJgYBadi5HotiFyrByEToGAAfID7RvgYYPRAdiw%2Btu8dBVCt9iqAvHcIkDO23wwg2zYAiqp4dxdDDkdgKjpHY%2FGWPhHLzpZMPCW8fG8fpjJ6ZcsiP6ptbQrE7uTK5aR1fzmvkDoWXclBuw61TKivrRHn%2F72RSWG2EiHzogqFcl7byrdN5yt2K0NxSaC526hOCVaKikKmzs6ef8qGU5RS9nSX04I%2FizIU%2F76U47%2BK4fu3rzYznu9Nfxnl6Pm8plKV7Ypn6StYlBZTgpNMCDmVg6FqEbSSSxZiKpwl32Tf%2FMJXsKnCyB4ou13YttN2Pct0Paceo%2FuePxnA95z9tYY1F963hAV6h2XHGYgCdfyrcwjoS7J9MdIeogwBZ88iR2DmnApaN%2B%2B6x%2BVdOxgir%2FgGZLffw3Bxe3sIuW5kWFLOaSo6UBZP5SlG4pcj0TWLYbFGsdIT3Qq84BT7Q3F96NkDJEMEcmHzLa0%2BWJTqV8m8ZrVu0GIAuKA9RUE3LEJKSz%2BUdCayfevwRByyBHFjopKl3fscR9x4f1D6MMTZoEPc%2BIXEXdjAOTzTgMxNDOaupr9dfyDauv7mes6l9zLiuh4npjoXb07fIVev2haCCVbWa7215vuht3YK69Jy65PZwJ7qBkN5qjHTHsabmeqBdLUq0KutwiwON1VJ%2F12cogzWP2RVeGFPfmZZ6Jz%2FcuF50HZ28tKy0DvuugoMgtgRhbRmydOIU6bFsWu4REScVzHHtBXPiOyY7W6aQ0qk3ry5a9536NToOYt9em2sxybWoAdrf4gzi3k1GN4spt8WdzeL8I8b8zx%2FYt5YEhrdD5odNFDqu9HXJodOEndemhy6hYUx0dvmBrPQixiCHP1iXt19Fnn916G4%2Fi9xa%2BRre%2BK%2BjNxJ5wvH5GwVes%2FHJUgOfli6YjA94nat64QrTIgWBGOIglUkL9U4o%2FdI6%2FGjAC1XQ0W7oB3tdilDY9%2Brx%2BjxzrGGyC2mVxjIajad0bJCatW9BxBFW8z%2FlJXMpWUB1f6rbLvijaq2lrjLikdAyZ6kkl0rSYHSmgS1oKtmkDReTP3FwdhamXrbyCqzbctO8VOvJzF5A%2FkusNqB2e8awLG%2B63aPad0gMJzzAvNLiSjkmgvbsAzBsazsumYnHIiXxbKokWFTPJsFIdxwWt%2BUa1fikVgBsZ5gneI4ltO1b8v7qu2yLioNvRsflCO0rU4JEwZjLBbviOXkmn1elb%2BDZdjOhPVPAtWe1ZYqXcpixE4y%2FVecFkDfl9q%2B2tcZIDzV2Wqf%2BfxO%2Fzeid2FEgd%2BOOI5rGpFzLiMyz083KMGFIFbQYny2670pUHakYTi8SVWHq%2FYnPLevTmnbgFX%2BhiLKaVcjE9PZx33n3NNpEs3m75OqzNL8ERhY%2FAs%3D"><img src="https://github.com/bounswe/bounswe2018group7/blob/master/docs/diagrams/make_a_comment.jpg" alt="Make a Comment" border="0" width = "100%" height = "100%" align="left" /></a>



# Sequence Diagram 2: Delete a Comment
**Actor:** User

**Preconditions:** 
  * There is a Memory Post with a comment.
  * The user owns the Memory Post or the Comment. Otherwise the user must be an Admin.

**Actions:**
  * Clicks on the `edit comment` button next to the related Comment on a Memory Post.
  * Selects `delete comment`.

<a href = "https://www.draw.io/?lightbox=1&target=blank&highlight=0000ff&layers=1&nav=1&title=se7en-delete_comment.xml#R7Vpdk6I4FP01Vu0%2BtAUEEB7Vtme3qne3q%2B2pmX3aihAx1YFYIba6v34TCAgEbbSxZ3p2fJHcfMG5J%2Feeiw7ANN59YnC9%2BoOGiAwsI9wNwO3AskwAPPElLfvc4ozs3BAxHKpBB8Mc%2F4uU0VDWDQ5RWhvIKSUcr%2BvGgCYJCnjNBhmj2%2FqwJSX1XdcwUjsaB8M8gARpw77gkK9yq%2BdURv%2BGcLQqdjYN1bOAwXPE6CZR%2Bw0ssMw%2BeXcMi7XU%2BHQFQ7qtmMBsAKaMUp5fxbspIhLbArZ83t2R3vK%2BGUp4lwnKTy%2BQbNSjD8B4SuNYzs%2FvkO8LVMTNruXlJib3eIkITkRrskYMx4gjJnqIMj8cbJPtCnM0X8NATt0KvgjbisdEtExxKVzIoZjCyjYhcJ3iRbarISwMBRuW4hf0iNKcKdJKN1zuNC0ZII364ytEXhDjaFcxKTg%2BISruk%2B3FENXrK8%2FsCy6r9vbAg9LbqwoHgKuMUHEvKpc%2B4C8ulAuO%2BM%2FQ%2FdH0QgW7NcUJz7ZzJgPntuEMyviKRjSBpOoOHSLvXIhspwaR24aQDlAf%2BDjvhY8GRgtkXfExR04ngOw%2BADI%2FIEDWOwJkWhpAZbgzbiGHC5iiDxj5lmIxlUfNniIhML5pKARXZ3IHzKxzQWuefaNbcDT9PiBzNcjmn6fT2Xx%2BCjn5bFhInzHBUSJsC8o5jUUHSsKx1FISvzUSXZMQpisUqnmiW4HnncM%2FFBbS6wiQDBHIBefroq4FFjX1QXq%2Bwlq7zlpgNpBN6YYFSM2qSqPGQqbzykIcsghxbaHMS%2BXzdHOcrznubvz7%2Ff%2FYa3ZfXtMW6s9rRUCqi%2BfPqYgtP%2FOH6Lkxu2hp61oJxHK%2BgwRScqQzas5F4roXdW3r%2BUOAUZFHiIgHDyU6TSDFw%2FGMcIJn8EBAHVS44VRxUaIOVfgKxA4ZpM24FuMwlMtNUnEOcBI90fURxmZVdxbnsl5MyJQSKp2X0Oy4pZzRZ9QwRgyGWGzeMMvFC5Oo4e%2Byj7ATuEBkUhb5lSGzsTtx3foJVfesbimfS1mIWNu8N5GnLDU6SjSrD7qMTtPlT%2FqTNB%2BBNGVd9VpY7oM0VgdZX8mW44DTqofvJRwPggwc05rsOY6xev%2Bms4TTRkK9Sg5sFAQtBxS0QN1LBWVrUN%2FO7mdPs38eZ9O%2FHvXzeKa8XBAaPPcqIiugeAqAN%2BrKphzU3iF01ZVNgaotdERXHhYqBtLlMkVv1Z5A155hFmh%2F%2BbUvt35Pbrwp41EBv2Fe5sdSg5YLXa0%2BAHqoe2Ib%2FeXSj1vVNcEGl54%2Bzf%2FaSj26Tf9NBJKTP4bcMRij1%2Bu1pluqakPmKS9AQaBJDtGz8BzbuVZRZrn6y1fHb83%2BzttzUuG2U%2Bm%2FwnUlrGpcP4Eo2mH%2BVQqnoWGYqv131nZMV7Ur9VsmsASUbP%2B1PEeiUZshDc0pPTrunFjqtDjF6Su%2Bev5wZNkmGPnANIBtW%2FXj5npDa%2BR4rmW4nu867oVJ1PeHan0vW%2B6cTfo74bZ%2Bwh9RhFPhYcEyyyWyKlkwcRXJq9Y3Oqp2qZCx%2FzImF6i1GubGbgsk9brDyD59hQuzrl99Xb%2BOWngJ%2BqgvW96KQtLy68w7JdDGWW1B9uoJ1O4tgdrAHzbi%2BcUHTDQP%2F1jIhx%2F%2BFgJm%2FwE%3D"><img src="https://github.com/bounswe/bounswe2018group7/blob/master/docs/diagrams/delete_a_comment.jpg" alt="Make a Comment" border="0" width = "100%" height = "100%" align="left" /></a>



# Sequence Diagram 3: Create a Memory Post
**Actor:** User

**Preconditions:** 
  * The user is not banned.

**Actions:**
  * Clicks on `Create New Memory Post` button.
  * Gives the desired parameters such as Title, Story, Time, Location, Media.

<a href = "https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Create%20Memory#R7Vxdj6M2FP01kbYPO8L4I%2BRxPtuHHWnVadX2aUXASegSPAJnZ6a%2FviYYAjYJJIshQ2allcAYY87xvffcOyYTeLt%2B%2FTV2n1ePzKfhxLb81wm8m9i2jaB1hcVB2vaWtU0JyBqWceBnTaWGp%2BA%2FKhst2boJfJpUOnLGQh48Vxs9FkXU45U2N47ZS7XbgoXVpz67S6o1PHlumLfmL5C2%2FxX4fJW1O%2FZ01%2F4bDZar%2FNmAzLIrazfvLN8lWbk%2Beyk1wfsJvI0Z49nR%2BvWWhimAOTLZfQ97rhYTjmnE29xAPN8hZD6bL7wFtiz0eSqH%2BOGGG%2Fm%2Bcqb8LQcgZpvIp%2BkI1gTevKwCTp%2BeXS%2B9%2BiJIF20rvg7FGRCHiyAMb1nI4u290Heps%2FBEe8Jj9p2WrhDPofOFuCInQGNOX%2Fe%2BFijAEiuNsjXl8ZvoIm%2F4DCwJsFxjOd4vO7pmjmxblagiM9noykWyLMbeoSgOJJD1oNZgeBtTl9N0XPH%2Fka7ZdrZfWcIPoLuFj0X8SV6sgfPh4W5GiAZnxCLaAYykCiLSQQS4BkTYAYaAWJZrW9gB0PJs4nzOiSmB%2BjtdBgmnsQDLtv5MaDyxSSjmcDNPj5a8WEsldIXBPaeHm3V47fEUrJsUokCY9xd3TkNBScADFokuc8Y5W4sOYXrhxvW%2BL7fclOBfbP%2BVxrgOg2V6L2eKGbAND4NIEJT7JKublQ4ArnDk6BzBunVugiJgtXAe1BfOVJ6ymK%2FYkkVueL9rvam6lxKG%2F1LO32Q8cDecpbAWI3xhKeTbftkz0wcdBlXMi21ij%2B5bcRJZ7sZLyve%2Bs1XPT0xDlwc%2FqlOog3t763Ucu2%2BlDs8siHhSGvlr2rCjvbDF3L8Bxc8f118cZDPYEV%2B8yonmijuOI53YShUEUGMsqMZYkBGHBiz4rqzlZ5e4tiYhVtYktKtDZNYp7zqwuNGsYaDMgrWBjjU6pIoK%2BZy98zrcv3ujK1TPOVkdPDOrs88PInUBt4WocGjdKq2ZhpAn5auCk3hjXgWjRoZWNatscqVO8gRCNK4RUOvA97f%2BrQ79Kj9dRAanmYAC7DIDtpk1ijQG1tuc4Qvz3FSdfvplvFzAqZq6DcsF0bg4nL%2BNhgh7Wk0tQF3%2B1yMRUw3qn1BH9DXgf6fNV1ie%2FZNficRUS5fS0%2FxazxlIsfgaUhBSz2NrffYTpDjjI6VzoYttxZDUIlNbods40B6h24221GXBYyjj0XidIFJqYIAM6gSBo5HQpQG2NSXfTVZFibIrZ5ej2ODs7C5s9NjUDysC0Z4errc09DeQ%2BoEzTP3IiamfmbwG2OdRcDFjPDMjoQtiUF3HTruIc6x97XuOQXvRw9ng9nJedQAAgIbIh7hTVy5BHYm7xoFMijugV8UKcXc315bBaOSdGqeHlnd6hBp76Q1rf5lCGgOkPwL0ytsQEmEwb4Zh1QnZEOa7XY72Z1bjUB2JBzzd96S98rzpDgOCIyejtLSSjefRJLkg48a6e%2B3PuG3duBPKL7KmXsNDj2HOblHF6F17KxBBOGyuqqcn2Z%2BA%2FgjWdNRLVdkVALEz5FLNV8FHDnRINSihHqITc6DGgUzmQFAP0I%2BptY3X1pASnoutGgPZmp6Edml8g9bnoMzsDhe3s8DYe3Fb3eerbho%2Frr8B7QxbVG77Fgx4dlaCAY3ZeJCRsKVKDW3HWWfF7frnGLSXFmWMCxfYeaHjQ9gdKm7bHQm7xoGMCruaLVypsBt1YZucl7SbahSMvrBtNyey%2FdW%2B4HlsHBnMk2HlOynooNM8GXYaBuqqqI3V5zQWtZvuMCE09DLV%2BIvaimGjmg3K%2FRl2HkirRe1LqxLWcdBjeEPnsbNoMO%2BqFW2dE%2F9oqCUJ6kCGPuXKn9P2Uy6lvwHPinTRqi2p3vfzKSUPVPNFQG0KZ%2BZzY6SLSuXTDGvMEp%2BoPnBYiY%2FaKMzIv05%2FgSMFMXSTJPDq1ugpDqz0znU%2FSZC3dV0xmjqn%2BTnNktSBTObDqMXWxyamioJHqdyRVTiMVADRnk9c%2BqFd%2FQgAqxbUlnaIyRU%2BPJRJ4vNNtpek1jXuhlWK2NYoKH4b5lMWvb6lsevbncvdEQt4lRY07I4U3EbAN7jEkxzfYJEMdOTSgBISMZi13ObXjUur2dM1dpemfq0%2BtEtr8VMvreXEleWAiqRwrKk8%2F0rjQEw3JWCL5LuyN1XwYTUlai8hoCohiDIbo%2Famp6VUEBuP19oQUeAe9jN4rCe9Fxap1OV%2BcqQiVq%2BRSs%2BPR245Wpwa2HKOS3slphVbeUelCqWQStS9LW2tZkoaBjJpM%2FmzPyg7ijJls3%2BfJQailxguhzF86vYY1ci0gYxSppckxkxZkz87lbN%2Bzey4esV750xBWi8xnExah9UKcbr74e6s%2B%2B4n0OH9%2Fw%3D%3D"><img src="https://github.com/bounswe/bounswe2018group7/blob/master/docs/diagrams/create_a_memory_post.png" border="0" width = "100%" height = "100%" align="left" /></a>


# Sequence Diagram 4: Edit a Memory Post
**Actor:** User

**Preconditions:** 
  * The user owns the Memory Post.

**Actions:**
  * Clicks the `Edit Post` button on the Memory Post.
  * Changes or deletes the desired fields.
  * Clicks `Save Changes` button.

<a href = "https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=editpost.html#R7Vttb6s2FP41kbYPrQAbCB%2FTt21Sq1XrnbZ9unLATdglODLObbJfPxNsXmynoSmEKLmVKsGxcczzPOf4%2BMQZgdvF%2BheKlvMnEuFk5FjRegTuRo7jQGBdu%2Fwit22EzbWhtM1oHBVWuzK8xP9hYbSEdRVHOGt0ZIQkLF42jSFJUxyyhg1RSt6a3V5J0vzUJZphzfASokRa5Xxz%2B19xxOaFfez4lf1XHM%2Fm8rNtLyhaFkh2Fu%2BSzVFE3momcD8Ct5QQVlwt1rc4yTGUyBTPPexoLSdMccraPABgBHw0DT0Ljn0YuVe24xVjfEfJSrywmCrbSAQoWaURzoewRuDmbR4z%2FLJEYd76xonntjlbJPzO5pevcZLckoTQ7bMgQnj8GnJ7xij5hmstXjjG01feIiaAKcPrne9ll2hxtWGywIxueBfxwJUUi5DZFRT3bxVfgSVs8xpXnmQGCZXMyrErGPmFQNKMqm9rGN7f%2FfaFWyb8%2F%2Fn3F37JYQZrVL6tEd0tfCRlL6LRAOfDw13geRqcKUlxBzC6TRQdHUTbNYAIOsBQU%2BY40JDCEXdMcUsom5MZSVFyX1lvmkqtqRKvY%2FZ3br72XXH7j2xK%2BVTrbfm9bIxQNi%2B5%2BRczthEBCq0Y4aZqGo%2BELEW%2FYuL5bN%2Fngb8cWdEQN1XEEJ1hVrfpfFGcIBZ%2Fb47fKfyBpWn6DzyLM4Ypx8Ox%2Fsww1Qji4W2ZX64WySRkuTJvcj3GPJg%2BoilOnkkWs5ikvMuUMEYWvEOSN9yg8NtsS15N66%2Fbv9oYkySe5c8yosQcsmJJnHJvkCuA1U1YsZWw4ukOAUxBpQ9%2FCMD%2BQP0JB%2BlX2%2FrbGMSud3I%2Bqf7toxNK0abWYUnilGW1kZ9zQ430QI2Cypr6sf78ophBRXv5KgcqQV9uPrdkd%2BApgdvAwDZ4CnQNKwfsxVXcs3IVp42rwCFcBfqK9O33XWVP%2Fx5cxTk9Vyk1fxq%2BAk8PoTIpPw2E9B3Sahkhhn96wosl3Xxdkox95Qb0s4Ycx4A14THk7c0kX5iQyHVCjhmmhiRoEUfRNk6Z%2BGgy1gElUKXEdzVKSprqnHSxv9Ip8TVKOBckH9VDixyAdJott29u8ZyTnS8vACoLLzC4ytFoGe%2FwlPPFXyZ7lV8MiL9t6Zu2PX5h3U3PlxzP8q8V9zCUNPzj0XOC2YgHmgiZij6mPW4vS61ttdjkDo6QwcWPiNAp5msKQmBYDbXY%2FQ2O0LAa6rrm3wNCcFgNBfsRwmk0yb9eyte7BGVZHJpLzva15Xi1mrN1bckS9DOmMZ9tvlTW1rz9FQMdxRpKpgq9tH2sHKDt3z3fURYLpzlEUcgQT71TCNAGUkumRbFDG%2BijBQpfSl2Z8K55af29ngsUZYX5h9IUgSiVIv9gpTUHAnZfSoPGCe9WGjTOq0eltSgb%2F1AaX3g6UhrsLaZB44TbKg32H9Na7HMuUmmg6fKHx7TmQLC3mOYbJ7xbab5xXj0qrcVu6CKVpix6XcU0cKSYJifcevXsP6bpu0pZ27QeSYi2xxpU6Z1NJc1Xyv%2FOkGVm2971jQy3feGOekE8jAflQf8apuThCUcxuhwiwLAOsfuLF%2B4QLLkgjwDDeoReN6qIQLPLoQEO6g8y3flUWiiPhZY3RVIYQHmvZoUykbzimSOEjUwygM6OVLJxwHTUMq%2Fcd2JIJEcHHa47ToYKlaPGcKwIoW2G6lo7hLcnQ%2B0kKXTanMnsXGcHSWYootXTTjA4kGh730C9Eq3vM7NVGOIsO9%2BQrh7Wg6ZTWMcL6fr%2B6%2BwZcNRFtb%2FDJfy2%2BhVS4TLVT7rA%2Ff8%3D"><img src="https://github.com/bounswe/bounswe2018group7/blob/master/docs/diagrams/edit_a_memory_post.png" border="0" width = "100%" height = "100%" align="left" /></a>


# Sequence Diagram 5:  Search
**Actor:** User or Guest

**Preconditions:** 
  * The user is on the system.

**Actions:**
  * Clicks the `Search` section on the Home Page.
  * Writes some keywords, tags or usernames on the search section.
  * Clicks the `search` button.

**Sequence Diagram:**

<a href = "https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=search-2.xml#R7Vtbc9soFP41nkkfkpGE5MtjnDTdh3Qm0%2Bz1KYMlbGuChYtwnPTXL0igCyBLspV223WmMxUHBOic71zBI3Czef1E4Xb9mUQIjzwneh2B25HnTTxvJP450ZskjN2csKJxlJMqhMf4G5JER1J3cYTS2kBGCGbxtk4MSZKgkNVokFKyrw9bElxfdQtXyCA8hhCb1L%2FiiK1z6jRwSvpvKF6t1cquI3sWMHxeUbJL5HojDyyzv7x7A9Vccny6hhHZV0jg4wjcUEJY%2FrR5vUFYsFaxLX%2FvrqG32DdFCevygpTTC8Q7pHac7Yu9KV7s1zFDj1sYivaei3sE5mu2wbzl8seUUfKMbggmNBsPAJjN7vh682WMcYV%2Bl%2F0JOkmYjW7uXX7OC6IMvVZI8ls%2BIbJBjL7xIRJnBYD2pdRmirauSMz3JRFKpKyKuUpu8QfJMDvzgMG8RwRpuB55Y8zXmS8of1qJpxv%2ByZRgjKjZZzCcY2IrHncbfB8vEY4T3ppvEY35DpHgGpbkh5I2bxET1xQG%2BSu0aGMMt2m8yFZ1OIWicEfT%2BAV9QWmukIJKdkysdFMoWjZUABxFCgEKw0427yYO5TOGC4TnhUYomSck%2ByADOE72V%2FQoxXNboHQHNzEW8v8T0QgmUJKlUXE9E3HFQhDHq4TTQo64jImnQFD2ejOJLAnJsYnIwlpUERnMBkCkbyDyM9qQbHsPJGUm%2BG4hgwuYojMsf3FYTtzjYAmCAWAZtHuZCia2JE5YtlowHwW3GsgIZWuyIgnEVZiVond%2BddH7fUXvBzXJ20VvSn4IezQ2BP9HavOBZzP0c2KxtxmagjoYO3vH6QBonJhmCFzbAXmG3S8Fu8lxqBtPBkDd9Oz8hpP8pK%2FkNedXiLnF%2BQVDSH5mSj6YqxTRyQxPcGuAoS7Nvtn3OJyixdKU0Xg893pm3715fenWmQ2mFmZbs%2FEBmK3mrXB7hdjTJst%2FnrY8%2B0kvPhzSPPGdcQjxtUThgjBGNrwDJdG1qCkJGibhc6sqdVQDFK3Qo9wKwguy%2F1gS5hmBd6hdZfvgLPlb4iJr%2FCMaV6KKIwkVq5CNajSdKdnRUBW7ZETJIOUcG1UjdrHFLpJ3rhwPAE3T8iZFGDLuwGrL2wQtJ38QBrCiv1MtenU0rORfIt8q4cIlBt8qw6RdbV4nqOdHwNcKZ8a%2BtPGgZbzXc359P27b%2FPYov3n%2F2vhZy3hgl0OpnTnHtbcV%2B8lymSJ2cIVJgwSKOXJ8GpLODEMByW62QgUQpa1IM7N88XWHxCTXj4zGyeontBdrQuNvIqzEh9S%2FVa9P1FpXQ4urh%2B8NWmtMBNomGhAUHWrhlSzgOmRChgUM7oWIH0gas5jU4NAg%2B%2FJkwIQSI5qbtwb8jdLt7rFnpoMGtjh4CP9sVsu%2FoFWccmfFgx1LAjaGG8GFZJFus7bTjZTnc5rcODtYnaNU5FOwTLTMuBvuGJE5l1sJTjFaskaRpTxQ43bjd9G4vfSHEZIL6obRcsYxsQgNDCE0s6B8yCSek5dh09ZG69eWvQxRtHXNqu19nJ0h5CqXKWx%2BvCDPFnK6Ut%2B2ikpPV0q2iHfNI5iuiyIH75aimf6ooPx4F1uGzo4%2F0WKr0RChM9ADKj2nbfCdvUNnVZLW1mkJDZvCPn2XraFCc4x5TBRglqxN1Mua4RnvR%2BD9UgB%2BOqvbtfEwgNeKPUEQvAvgx2CmreNfBT0gP9VyR8Ncd42ONQ4NowBmlRxiZqD5fapUEUTTZXii8zxwF0QlvYMXnzoUeSu6LVW0ptsH2aWKd8drX4UJgS1iONHlSJ77KmDsi%2BSZFukYEw2Y5x0uy9YvTPyX67O9w8lx3ex4gSfN1ncp0KqoRivQ7rgv%2Fdkrsyc7xfernxo%2BUU8LB6qfTrX7JUFLPRRMCvCpN1oqlsDT3%2FC7BZo9apCGZ9a5NZwZ8swapBlo%2Fk%2BDTPQas%2Byg48qVrfykw3fGst35oKNPWOpqunI5kA66Xj1enOhnGAPFpe4MWNfpFpXqxYaJo33o903EVAR1KKQKd%2FSlilsF6xDDNBWlo4OuuCjd9Ha5PzraarDt3rF5hDFRxyp7X4AC7R6GcTtdryw49n1ZAX0MxsyatLKxAhMj8QMDBYvx1x3JTa4CToWUW%2BP8DKl25Py0j9n66Rm97QmNLuT%2FnFvXpq3Pj5zqFv%2BD2g7%2FknxHDXb%2FxxW43zFe9R09YLUcV%2FgW%2FfKGCFdtpe%2BTsZFHu2ccnIQD33J%2Fy1oHHwQHHS4vn%2F2QXT6n%2BiFfv4P8Tn7Ib7u84dj3NZgfMovOBsbOx2zvdylZy%2Fp8y7G4zby4R5RFeLP8dV8OlfIXlODjvw%3D%3D"><img src="https://user-images.githubusercontent.com/14983171/37868820-f361469c-2fbd-11e8-9678-f6e605940191.png"/></a>


# Sequence Diagram 6: Annotate
**Actor:** User

**Preconditions:** 
  * There is a Memory Post to be Annotated.

**Actions:**
  * Clicks the `Annotate` button on a memory post.
  * Selects the desired point or area.
  * Writes the text for annotation.
  * Clicks the `Done` button.

<a href = "https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.xml#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1VTzNU7t7_1Pb5zM4Ww09bEMVJXlns9aC%26export%3Ddownload"><img src="https://github.com/bounswe/bounswe2018group7/blob/master/docs/diagrams/annotation.png" border="0" width = "100%" height = "100%" align="left" /></a>


# Sequence Diagram 7: Like a Memory Post
**Actor:** User

**Preconditions:** 
  * There is a Memory Post to be liked.

**Actions:**
  * Clicks the `Like` button on a memory post.

# #8 Ban a User

**Actor:** Admin

**Preconditions:** 
  * The user is assigned as an Admin.

**Actions:**
  * Clicks on the User to be banned.
  * Selects `Actions` button and selects `Ban this User`.

<a href = "https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.xml#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1VTzNU7t7_1Pb5zM4Ww09bEMVJXlns9aC%26export%3Ddownload" ><img src="https://github.com/bounswe/bounswe2018group7/blob/master/docs/diagrams/like_a_post.png" border="0" width = "100%" height = "100%" align="left" /></a>


# Sequence Diagram 8: Ban a User
**Actor:** Admin

**Preconditions:** 
  * The user is assigned as an Admin.

**Actions:**
  * Clicks on the User to be banned.
  * Selects `Actions` button and selects `Ban this User`.

<a href = "https://www.draw.io/?lightbox=1&target=blank&highlight=0000ff&layers=1&nav=1#G1zJq_t-KzxOkPnTI9gmmayF-MBo5_R7RZ"><img src="https://raw.githubusercontent.com/bounswe/bounswe2018group7/master/docs/diagrams/ban_a_user.png" alt="In Progress" border="0" width = "100%" height = "100%" align="left" /></a>



# Sequence Diagram 9: Sign In
**Actor:** Visitor

**Preconditions:** 
  * The visitor is on the System.
  * The visitor has an account that is registered in the database.

**Actions:**
  * Clicks the `Sign In` button.
  * Fills the `E-mail` and `Password` sections.
  * Clicks `Sign In` again.

<a href = "https:"><img src="https://github.com/bounswe/bounswe2018group7/blob/master/docs/diagrams/sign_in.png" border="0" width = "100%" height = "100%" align="left" /></a>


# Sequence Diagram 10: Sign Up
**Actor:** Visitor

**Preconditions:** 
  * The visitor is on the System.

**Actions:**
  * Clicks the `Sign Up` button.
  * Fills the needed `Username` , `E-mail` and `Password` sections.
  * Clicks `Create Account`.

<a href = "https:"><img src="https://github.com/bounswe/bounswe2018group7/blob/master/docs/diagrams/sign_up.png" border="0" width = "100%" height = "100%" align="left" /></a>



# Sequence Diagram 11: Recommendation
**Actor:** User

**Preconditions:** 
  * The user is logged in the System.

**Actions:**
  * Visits the `Home Page`.


<a href = "https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Sequence_Diagram_Recommendation-2.xml#R7Vrfb6M4EP5rIt09tAIMJDw2abv70D1V2%2Fv5tHLAIVYNjozTtPfXnw2GgA2BNLTVZRuttHiwPfZ833hmTCdgkTx%2FYXCz%2FkYjRCaOFT1PwPXEcaaOM5H%2FrOhFCXy7EMQMR4WoJnjA%2FyIltJR0iyOUNTpySgnHm6YwpGmKQt6QQcbortltRUlT6wbGyBA8hJCY0r9wxNeFdOZZe%2FlXhON1qdm21JslDB9jRrep0jdxwCr%2FFa8TWM6l%2BmdrGNFdTQRuJmDBKOXFU%2FK8QESatjRbMe624221boZSPmSAwukJki0qV5yvi7%2BUtsh3g2R%2FawLmuzXm6GEDQ%2Fl2J8AXsjVPiGjZ4jHjjD6iBSWU5aMBAEFwK7TPzZWpxT4hxtFzTaRW%2BgXRBHH2IrooFoGSHrs9Jr6rZOsaHs5MCaHiQVzNtbeFeFDmaDcNMEzzVUwycXwitMyXTDzF8mlBU7FpQhAz3xnGFHhv5OM2IXd4hQhORWu%2BQQyL9SFpM6LE93tZn9GFF3AohrCqTQjcZHiZa5WoMRRuWYaf0HeUFc4mpXTLpaZF5UR51wruHM%2BSn1Y%2Bb4JD9UzgEpF5xfYS8ZTmGzJoYOW%2F6k3pVFLFChNS63mb%2F6Rc7OoWJphI9P9ELIIpVGJ1YNiOarcpggTHqZCFgm%2B5EU8hoHoLXK8YogjpmXysToI6H71gBD66Bh%2B%2FoYTmy7unGTfJdw05XMKshbKftDwrWnp2k5b%2BUFqOcUz6ZgQBV39kn6fh2dNu1s86%2B60Ow2l%2F3lKjxIbilOfavPnEu9Y4Rhlf05imkNRZ1kx7zhp5%2F1jktTBoW86l13LkmNi7Y2A%2FM7H35o1YmIn%2FfxMptGN9F5Nj9CRw9K5Hzmz9cIaWKxM43587FXBtgI4AwEUTAGfaYv5W%2B49g%2FraaocX%2B52b5sgaZDTzmxjB18HnKfWRaVUa00sucYYecE3inQ19OXMM%2BRvxHkrvZj410sl9%2BPcQGuU8cQnKlLLOknNNEvEBpdCWvSKSM0PCxF96B0KAoRg9qKYgs6e5mL5jnAvGiXNUhhDK6ZWF5EaNMySET2294hdQ3BEbr0nIA0AJW0WSIQC7ywIb6NtTU5PfSw2phUMuAHEvz%2BWInatQee2F%2B%2BFLrphy3W4%2Bj6fG1S52%2BdQU9%2FUH7PvZULVasjS6XT1erDPGJTu4KiWF8N6OKSNNpkgi6Nlm%2FlbUFuBJ9ZZVxpj7QS%2B4TqWu7zbPN1hOzDuoaE4GgZ6LCc42JXkMR80bOAL9WUV6FXCJYkeBOAiyyE8wxbZChA%2Fn91a1JJE61HKW1eBwhBgVmtgFaQo4%2FQrJhmxdM31GMMxFPRYLQUsz7MJFWSJfZJm9bw0TF3YCGmzAHb1qUydoc7ot2M7uBW05V%2FW7XUgCCVrwTskxkmTiNf5eN6wt3HJBsoPmACdq0BTQwBmjeZ4r4kRfC%2BunXVh20QT9GHeyYKSIk3ID%2FbWqtCKLZKjzRioe%2B67xV9WobRjMsVssOFH0jmK2rW8CD5ipL0NdH9poRvBYjeCfmri9lzvfKgO9rmYMx0XgBv%2BWTx43AhQ24WT4yCaQblOowi9fqWJl9VHqInjH%2FWzrupa1a%2F%2BStAMxUu3ZQH045hlZLF6JcsrX7vYuR6iUbBE3qWP6lN4g8x1ZMjtelqYvWjuUeHtFVBXVEAtea6nvr9bBRC6qWDzN3OP9MWCRkuQcVt3bq82EhL5O7n8PDTvYX4S4WsJvuEoziLa6lMWoavJG3eJ2aurzFA0eP0HW4vSMcbYTfN8L1vcMjenxYv%2FBz9e%2Bj7%2BvBwMzvPj347GOkll55A9OroyOk366nOz56h%2Fr3RkdbG60Z5p09yywCfq7E8n8U9oB%2Bt%2FVGQQ%2F0XKrrIa%2B3vz5%2Fj4Pp4Q54PZf2WrDT%2Bh8Z6sRu3jVdFc39H7kW3fd%2FSAxu%2FgM%3D"><img src="https://user-images.githubusercontent.com/14983171/37868019-75d265aa-2fb1-11e8-98de-36f6c03abd6a.png" /></a>