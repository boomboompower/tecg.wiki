> Please note, ch_dome currently (24/05/23) does not run with only the experiment enabled. Additional server flags are required.

An experiment for a creator home page. The experiment (once complete) adds feature cards, and some insight boxes for affiliate and partners which make suggestions for their channel. 

### For non affiliates
![image](https://github.com/boomboompower/twitch-experiments/assets/12974350/332b5849-8ca5-4b33-afe4-d55f0d422ab9)

### For affiliates & partners
![image](https://github.com/boomboompower/twitch-experiments/assets/12974350/60f679e1-d071-4206-aef7-e98567afbe05)

![image](https://github.com/boomboompower/twitch-experiments/assets/12974350/4fc5e42c-0612-4c03-8118-32bdae71338b)


Mock Payload
<details>

```js
{
    creatorHome: {
        __typename: "CreatorHome",

            clusters: [{
            __typename: "CreatorHomeCluster",
            id: "FAR_FROM_AFFILIATE",
        }],

            id: "498578857",

            panels: [{
            __typename: "CreatorHomePanel",

            cards: [{
                __typename: "InsightCreatorHomeCard",
                currentValue: 1,
                identifier: "HERO_INSIGHTS_STREAM_GOALS_EXP",
            }, {
                __typename: "StatCreatorHomeCard",
                currentValue: 6,
                targetValue: 50,
                identifier: "HERO_STAT_GET_X_FOLLOWERS",
            }, {
                __typename: "StatCreatorHomeCard",
                currentValue: 5,
                targetValue: 5,
                identifier: "HERO_STAT_GET_X_PEOPLE_CHATTING",
            }, {
                __typename: "GenericCreatorHomeCard",
                identifier: "FEATURES_STREAM_SCHEDULE"
            }],

            type: "HERO",
        }, {
            __typename: "CreatorHomePanel",

            cards: [{
                __typename: "GenericCreatorHomeCard",
                identifier: "SHORTCUTS_STREAM_SCHEDULE",
            }, {
                __typename: "GenericCreatorHomeCard",
                identifier: "SHORTCUTS_STREAM_INFO",
            }],

            type: "SHORTCUTS",
        }, {
            __typename: "CreatorHomePanel",

            cards: [{
                __typename: "GenericCreatorHomeCard",
                identifier: "ACTIONS_PERSONALIZE_CHANNEL",
            }, {
                __typename: "GenericCreatorHomeCard",
                identifier: "ACTIONS_ADD_ALERTS",
            }, {
                __typename: "GenericCreatorHomeCard",
                identifier: "ACTIONS_SHARE_MOMENTS",
            }, {
                __typename: "GenericCreatorHomeCard",
                identifier: "ACTIONS_EXTENSIONS",
            }],

            type: "ACTIONS",
        }, {
            __typename: "CreatorHomePanel",

            cards: [{
                __typename: "GenericCreatorHomeCard",
                identifier: "TIPS_REMIND_VIEWERS_FOLLOW",
            }],

            type: "TIPS",
        },

            {
                __typename: "CreatorHomePanel",

                cards: [{
                    __typename: "InsightCreatorHomeCard",
                    currentValue: 1,
                    identifier: "HERO_INSIGHTS_STREAM_GOALS_EXP",
                }, {
                    __typename: "InsightCreatorHomeCard",
                    identifier: "HERO_INSIGHTS_UNIQUE_VIEWERS_LAST_STREAM"
                }],

                type: "INSIGHTS",
            },
            {
                __typename: "CreatorHomePanel",

                cards: [
                    {
                        __typename: "GenericCreatorHomeCard",
                        identifier: "FEATURES_TIER_ONE_STANDARD_SUB_EMOTES",
                    },
                    {
                        __typename: "GenericCreatorHomeCard",
                        identifier: "FEATURES_CUSTOM_SUBBADGES",
                    },
                    {
                        __typename: "GenericCreatorHomeCard",
                        identifier: "FEATURES_CHANNEL_TRAILER",
                    },
                    {
                        __typename: "GenericCreatorHomeCard",
                        identifier: "FEATURES_CHANNEL_POINTS",
                    },
                    {
                        __typename: "GenericCreatorHomeCard",
                        identifier: "FEATURES_CUSTOM_REWARDS",
                    },
                    {
                        __typename: "GenericCreatorHomeCard",
                        identifier: "FEATURES_COMMUNITY_CHALLENGE",
                    },
                    {
                        __typename: "GenericCreatorHomeCard",
                        identifier: "FEATURES_STREAM_SCHEDULE",
                    },
                    {
                        __typename: "GenericCreatorHomeCard",
                        identifier: "FEATURES_AUTO_MOD",
                    },
                    {
                        __typename: "GenericCreatorHomeCard",
                        identifier: "FEATURES_GOALS",
                    },
                    {
                        __typename: "GenericCreatorHomeCard",
                        identifier: "FEATURES_CHAT_RULES",
                    },

                ],

                type: "FEATURES",
            }
        ],
    }
}
```

</details>