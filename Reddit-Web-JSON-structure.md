### For getting data from subreddit:

url & query:

    `www.reddit.com/r/[subreddit]/.json?={count=#}&{before/after=t3_code}&{limit=#}&{raw_json=1}`

parameters:

- count: post count number (useless)
- before/after: code to represent post to start from or end at. t3_code is within json. (default: latest posts)
- limit: the number of post to be fetched. (default: 25, max: 100)
- raw_json (always = 1, so some characters are not in html alt-codes)

Useful response JSON data:

```javascript
{
    kind: "listing",
    data: {
        before: {{ t3_id or null }},
        after: {{ t3_id }},
        whitelist_status: {{ data status: nsfw, etc }},
        children: [
            ...
            {
                kind: "t3",
                data: {
                    subreddit: {{ subreddit_name }},
                    title: {{ title }},
                    author: {{ author }},
                    previews: {
                        images: [
                            ...
                            {
                                source: {
                                    url: {{ url }},
                                    width: {{ imageWidth }},
                                    height: {{ imageHeight }}
                                },
                                resolutions: [
                                    /* for lower resolutions */
                                    ...
                                    {
                                        url: {{ url }},
                                        width: {{ imageWidth }},
                                        height: {{ imageHeight }}
                                    },
                                    ...
                                ]
                            },
                            ...
                        ]
                    },
                    post_hint: {{ type of post: image }},
                    whitelist_status: {{ post stats: nsfw, etc }},
                    name: {{ t3_id }},
                    url: {{ url of image }},
                    created: {{ date_created }},
                }
            }
            ...
        ]
    }
}
```

### For searching subreddit names

url & query:

    `www.reddit.com/subreddits/search.json?={q=searchQuery}{count=#}&{before/after=t3_code}&{limit=#}&
        {sort=sortMethod}&{include_over_18=Boolean}&{raw_json=1}`

parameters:

- q: search query, string type
- count: post count number (useless)
- before/after: code to represent post to start from or end at. t3_code is within json. (default: latest posts)
- limit: the number of post to be fetched. (default: 25, max: 100)
- raw_json (always = 1, so some characters are not in html alt-codes)
- sort: sortMethod (relevancy, activity) (optional)
- include_over_18: Boolean (1 or 0) (optional)

Useful response JSON data:

```javascript
{
    kind: "listing",
    data: {
        before: {{ t5_id or null }},
        after: {{ t5_id }},
        whitelist_status: {{ data status: nsfw, etc }},
        children: [
            ...
            {
                kind: "t3",
                data: {
                    display_name_prefixed: {{ display name with "r/" prefix }},
                    display_name: {{ display name, usually same as title }},
                    title: {{ title }},
                    audience_target: {{ targeted audience: gaming, photography, etc }},
                    whitelist_status: {{ post stats: promo_adult_nsfw, etc }},
                    name: {{ t5_id }},
                    url: {{ url of image }},
                    created: {{ date_created }},
                }
            }
            ...
        ]
    }
}
```

There might be more useful data, but go search it yourself if needed.