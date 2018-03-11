### For getting data from subreddit:

url & query:

    `www.reddit.com/r/[subreddit]/.json?={count=#}&{before/after=t3_code}&{limit=#}`

parameters:

- count: post count number (useless)
- before/after: code to represent post to start from or end at. t3_code is within json.
- limit: the number of post to be fetched. 

Useful response JSON data:

```javascript
{
    kind: "listing",
    data: {
        before: {{ t3_code }},
        after: {{ t3_code }},
        whitelist_status: {{ data status: nsfw, etc }},
        children: [
            ...
            {
                kind: "t3",
                data: {
                    subreddit: {{ subreddit_name }},
                    title: {{ title }},
                    previews: {
                        /* useless data, cannot be accessed */
                    },
                    post_hint: {{ type of post: image }},
                    whitelist_status: {{ post stats: nsfw, etc }},
                    name: {{ t3_code }},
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
        {sort=sortMethod}&{include_over_18=Boolean}`

parameters:

- q: search query, string type
- count: post count number (useless
- before/after: code to represent post to start from or end at. t3_code is within json. 
- limit: the number of post to be fetched. (Default 25, max 100)
- sort: sortMethod (relevancy, activity) (optional)
- include_over_18: Boolean (true or false) (optional)

There might be more useful data, but go search it yourself if needed.