Shown below is a **sample state** for the VinFlix web application which will be located in our application store.

```{
    entities: {
        users{
            1:{
                id: 1,
                name: Vineeth,
                email: "VineethSomanchi@gmail.com"
            },
            2: {
                id: 2,
                name: Reed Hastings,
                email: "never_reed_only_watch@aol.com"
            },
            3: {
                id: 3,
                name: Marc Randolph,
                email: "marc_money@hotmail.com"
            }

        },
        lists: {
            1: {
                id: 1,
                user_id: 1,
                video_ids = [1, 2, 3]
            },
            2: {
                id: 2,
                user_id: 6,
                video_ids = [4, 5]
            }
        }
        videos: {
            1: {
                id: 1,
                title: Good Will hunting,
                year: 1997,  
                maturity_rating: "R",
                runtime: "2h 6m",
                description: "When professors discover that an aimless janitor is also a math genius, a therapist helps the young man confront the demons that are holding him back",
                my_list: true,
                director: "Gus Van Sant",
                cast: "Robin Williams, Matt Damon, Ben Affleck, Stellan Skarsgård, Minnie Driver, Casey Affleck, Cole Hauser, Rachel Majorowski, Colleen McCauley",
                genre: "Dramas",
                theme: "Sentimetal, Heartful",
                video_url: "https://www.youtube.com/watch?v=hIdsjNGCGz4"
                image_url: "https://upload.wikimedia.org/wikipedia/en/5/52/Good_Will_Hunting.png"
            },
            3: {
                id: 3,
                title: The Office (U.S.),
                year: 2005,  
                maturity_rating: "TV-14",
                runtime: "9 Seasons",
                description: "This hit comedy chronicles the foibles of disgruntled office workers -- led by deluded boss Michael Scott -- at the Dunder Mifflin paper company.",
                my_list: false,
                director: "Greg Daniels, Ricky Gervais, Stephen Merchant",
                cast: "Steve Carell, John Krasinski, Jenna Fischer, Rainn Wilson",
                genre: "Sitcoms, TV Comedies",
                theme: "Witty, Irreverent",
                video_url: "https://youtu.be/cmJudQW0GwM"
                image_url: "https://upload.wikimedia.org/The_Office.png"
            }
    },
    ui: {
      what do I put here:
    },
    errors: {
        new_user_form: ["Password should be between 4 and 60 characters"]
        login: ["Sorry, we can't find an account with this email address. please try again or create a new account"]
    },
    session: { 
        currentUserId: 1 
    }
}