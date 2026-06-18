[Fast Instagram Post Scraper](https://apify.com/instagram-scraper/fast-instagram-post-scraper?fpr=data)

# 🚀🚀 Fast Instagram Post Scraper 🚀🚀

Welcome to the **Fast Instagram Post Scraper**! This Apify actor is designed to quickly and efficiently scrape Instagram posts based on specific criteria. Whether you're looking to gather data for research, analytics, or any other purpose, this scraper will help you extract detailed information from Instagram posts with ease.

## Featured

- hashtags
- mentions
- comment_count
- like_count
- images
- videos
- audio

## Want to get other details from Instagram?

If you want to scrape other Instagram data, use a dedicated scraper for that specific data type.

Related link:

- [Instagram Profile Scraper](https://apify.com/instagram-scraper/instagram-profile-scraper) — Scrape Instagram profile data and profile statistics
- [Fast Instagram Profile Reels Scraper](https://apify.com/instagram-scraper/instagram-profile-reels-scraper) - Scrape Instagram Reels from profile pages

## FAQ

### 1) Why is the Dataset empty / much smaller than expected?

The profile has no public posts, not enough posts, or Instagram is limiting access

### 2) What does `Restricted profile` mean?

A profile can be public but still limited for anonymous (no-login) access.
Instagram may gate some profile endpoints unless a logged-in session is used.
When this happens, the Actor logs the restriction and skips/stops that profile.

### 3) How does billing work for unavailable profiles?

The Actor uses one unified charge event: `restricted_profile`.
This event is emitted when a profile cannot return posts due to:

- restricted/no-login access limits,
- profile not found (dead link / non-existent profile),
- no posts found for that profile.

## Sample Data of Instagram Post

![Sample Data](https://images.apifyusercontent.com/5V20gr7siRKNtrKHfdc4yz_jb73WTW2V6cvfbIYh2JQ/w:1800/cb:1/aHR0cHM6Ly9pLmltZ3VyLmNvbS82NkwzcXB0LnBuZw.webp)

```
{
    "id": "3575882131314413302_225193095",
    "pk": "3575882131314413302",
    "type": "Video",
    "image": "https://scontent-atl3-1.cdninstagram.com/v/t51.29350-15/481405191_1156684699194992_5691024182121159272_n.jpg?stp=c0.420.1080.1080a_dst-jpg_e15_fr_s1080x1080_tt6&_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_cat=108&_nc_oc=Q6cZ2AHMNEweEx-b52hp9Pso8OLBvucTpk_GZVez6rzyfx4_zHASkuwWtPjrABooK-vwGtk&_nc_ohc=Jy3QMNOHgl0Q7kNvgHficNx&_nc_gid=e2172a74f32d4e8c9de6652b970f8b76&edm=AP4sbd4BAAAA&ccb=7-5&oh=00_AYCQu0VMaELc3DXyRf5xNFmLuG__mAG8Jau0I4GpOCVWKQ&oe=67C4C6B0&_nc_sid=7a9f4b",
    "shortcode": "DGgFdpDqY72",
    "product_type": "clips",
    "hashtags": [],
    "mentions": [],
    "caption": "“Women are dying,” one person in the audience shouted. “And doctors are leaving our state!” another yelled. A moderator tried to quiet the crowd, scolding people for “popping off with stupid remarks.”",
    "comment_count": 421,
    "like_count": 1549,
    "view_count": null,
    "has_audio": true,
    "usertags": null,
    "clips_metadata": {
        "audio_type": "original_sounds",
        "achievements_info": {
            "show_achievements": false
        },
        "music_info": null,
        "original_sound_info": {
            "original_audio_title": "Original audio",
            "should_mute_audio": false,
            "audio_asset_id": "903765741835840",
            "consumption_info": {
                "is_trending_in_clips": false,
                "should_mute_audio_reason": "",
                "should_mute_audio_reason_type": null
            },
            "ig_artist": {
                "username": "nypost",
                "id": "225193095"
            },
            "is_explicit": false
        }
    },
    "from_url": "https://www.instagram.com/nypost/",
    "post_url": "https://www.instagram.com/p/DGgFdpDqY72/",
    "video_duration": 133.44,
    "user": {
        "pk": "225193095",
        "username": "nypost",
        "profile_pic_url": "https://scontent-atl3-1.cdninstagram.com/v/t51.2885-19/243703439_1188462358328641_1593493214054989522_n.jpg?stp=dst-jpg_s150x150_tt6&_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_cat=1&_nc_oc=Q6cZ2AHMNEweEx-b52hp9Pso8OLBvucTpk_GZVez6rzyfx4_zHASkuwWtPjrABooK-vwGtk&_nc_ohc=iDbbdUXIt6kQ7kNvgHvEyxE&_nc_gid=e2172a74f32d4e8c9de6652b970f8b76&edm=AP4sbd4BAAAA&ccb=7-5&oh=00_AYAzJ5u1OwJay30Qlf5LDej562fUz5wRidp3kMcZh76DZA&oe=67C4B4B1&_nc_sid=7a9f4b",
        "is_private": false,
        "is_embeds_disabled": false,
        "is_unpublished": false,
        "is_verified": true,
        "friendship_status": null,
        "latest_besties_reel_media": null,
        "latest_reel_media": null,
        "live_broadcast_visibility": null,
        "live_broadcast_id": null,
        "seen": null,
        "supervision_info": null,
        "id": "225193095",
        "hd_profile_pic_url_info": {
            "url": "https://scontent-atl3-1.cdninstagram.com/v/t51.2885-19/243703439_1188462358328641_1593493214054989522_n.jpg?_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_cat=1&_nc_oc=Q6cZ2AHMNEweEx-b52hp9Pso8OLBvucTpk_GZVez6rzyfx4_zHASkuwWtPjrABooK-vwGtk&_nc_ohc=iDbbdUXIt6kQ7kNvgHvEyxE&_nc_gid=e2172a74f32d4e8c9de6652b970f8b76&edm=AP4sbd4BAAAA&ccb=7-5&oh=00_AYCj5a_3wCRBK_H1t1nkEFyIC8TS9h2r-gEwjrwW4h5tVQ&oe=67C4B4B1&_nc_sid=7a9f4b"
        },
        "full_name": "New York Post",
        "__typename": "XDTUserDict"
    },
    "owner": {
        "pk": "225193095",
        "profile_pic_url": "https://scontent-atl3-1.cdninstagram.com/v/t51.2885-19/243703439_1188462358328641_1593493214054989522_n.jpg?stp=dst-jpg_s150x150_tt6&_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_cat=1&_nc_oc=Q6cZ2AHMNEweEx-b52hp9Pso8OLBvucTpk_GZVez6rzyfx4_zHASkuwWtPjrABooK-vwGtk&_nc_ohc=iDbbdUXIt6kQ7kNvgHvEyxE&_nc_gid=e2172a74f32d4e8c9de6652b970f8b76&edm=AP4sbd4BAAAA&ccb=7-5&oh=00_AYAzJ5u1OwJay30Qlf5LDej562fUz5wRidp3kMcZh76DZA&oe=67C4B4B1&_nc_sid=7a9f4b",
        "username": "nypost",
        "friendship_status": null,
        "is_embeds_disabled": false,
        "is_unpublished": false,
        "is_verified": true,
        "show_account_transparency_details": true,
        "supervision_info": null,
        "transparency_product": null,
        "transparency_product_enabled": false,
        "transparency_label": null,
        "id": "225193095",
        "__typename": "XDTUserDict",
        "is_private": false
    },
    "images": [
        {
            "url": "https://scontent-atl3-1.cdninstagram.com/v/t51.29350-15/481405191_1156684699194992_5691024182121159272_n.jpg?stp=dst-jpg_e15_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi4xMDgweDE5MjAuc2RyLmYyOTM1MC5kZWZhdWx0X2NvdmVyX2ZyYW1lIn0&_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_cat=108&_nc_oc=Q6cZ2AHMNEweEx-b52hp9Pso8OLBvucTpk_GZVez6rzyfx4_zHASkuwWtPjrABooK-vwGtk&_nc_ohc=Jy3QMNOHgl0Q7kNvgHficNx&_nc_gid=e2172a74f32d4e8c9de6652b970f8b76&edm=AP4sbd4BAAAA&ccb=7-5&ig_cache_key=MzU3NTg4MjEzMTMxNDQxMzMwMg%3D%3D.3-ccb7-5&oh=00_AYB-i6_73MrvYdhewy3zD2jMJC6Mwb2S1ekgRvOAjxR-TA&oe=67C4C6B0&_nc_sid=7a9f4b",
            "height": 1920,
            "width": 1080
        },
        {
            "url": "https://scontent-atl3-1.cdninstagram.com/v/t51.29350-15/481405191_1156684699194992_5691024182121159272_n.jpg?stp=dst-jpg_e35_p720x720_sh0.08_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi4xMDgweDE5MjAuc2RyLmYyOTM1MC5kZWZhdWx0X2NvdmVyX2ZyYW1lIn0&_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_cat=108&_nc_oc=Q6cZ2AHMNEweEx-b52hp9Pso8OLBvucTpk_GZVez6rzyfx4_zHASkuwWtPjrABooK-vwGtk&_nc_ohc=Jy3QMNOHgl0Q7kNvgHficNx&_nc_gid=e2172a74f32d4e8c9de6652b970f8b76&edm=AP4sbd4BAAAA&ccb=7-5&ig_cache_key=MzU3NTg4MjEzMTMxNDQxMzMwMg%3D%3D.3-ccb7-5&oh=00_AYA2AcwyP61Y6ck4oB7NJn7zkgTLRW-5zKCljKgFCMn_SQ&oe=67C4C6B0&_nc_sid=7a9f4b",
            "height": 1280,
            "width": 720
        },
        {
            "url": "https://scontent-atl3-1.cdninstagram.com/v/t51.29350-15/481405191_1156684699194992_5691024182121159272_n.jpg?stp=dst-jpg_e35_p640x640_sh0.08_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi4xMDgweDE5MjAuc2RyLmYyOTM1MC5kZWZhdWx0X2NvdmVyX2ZyYW1lIn0&_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_cat=108&_nc_oc=Q6cZ2AHMNEweEx-b52hp9Pso8OLBvucTpk_GZVez6rzyfx4_zHASkuwWtPjrABooK-vwGtk&_nc_ohc=Jy3QMNOHgl0Q7kNvgHficNx&_nc_gid=e2172a74f32d4e8c9de6652b970f8b76&edm=AP4sbd4BAAAA&ccb=7-5&ig_cache_key=MzU3NTg4MjEzMTMxNDQxMzMwMg%3D%3D.3-ccb7-5&oh=00_AYBcz4BHEbFQ3oQoy9GbIxGOHTaUnt5o60TNIgHsdSh1Fw&oe=67C4C6B0&_nc_sid=7a9f4b",
            "height": 1138,
            "width": 640
        },
        {
            "url": "https://scontent-atl3-1.cdninstagram.com/v/t51.29350-15/481405191_1156684699194992_5691024182121159272_n.jpg?stp=dst-jpg_e15_p480x480_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi4xMDgweDE5MjAuc2RyLmYyOTM1MC5kZWZhdWx0X2NvdmVyX2ZyYW1lIn0&_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_cat=108&_nc_oc=Q6cZ2AHMNEweEx-b52hp9Pso8OLBvucTpk_GZVez6rzyfx4_zHASkuwWtPjrABooK-vwGtk&_nc_ohc=Jy3QMNOHgl0Q7kNvgHficNx&_nc_gid=e2172a74f32d4e8c9de6652b970f8b76&edm=AP4sbd4BAAAA&ccb=7-5&ig_cache_key=MzU3NTg4MjEzMTMxNDQxMzMwMg%3D%3D.3-ccb7-5&oh=00_AYAQ8_450Tbdlora51UtXhZOrVy3KCZIjOXhstMFPkzj5w&oe=67C4C6B0&_nc_sid=7a9f4b",
            "height": 853,
            "width": 480
        },
        {
            "url": "https://scontent-atl3-1.cdninstagram.com/v/t51.29350-15/481405191_1156684699194992_5691024182121159272_n.jpg?stp=dst-jpg_e15_p320x320_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi4xMDgweDE5MjAuc2RyLmYyOTM1MC5kZWZhdWx0X2NvdmVyX2ZyYW1lIn0&_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_cat=108&_nc_oc=Q6cZ2AHMNEweEx-b52hp9Pso8OLBvucTpk_GZVez6rzyfx4_zHASkuwWtPjrABooK-vwGtk&_nc_ohc=Jy3QMNOHgl0Q7kNvgHficNx&_nc_gid=e2172a74f32d4e8c9de6652b970f8b76&edm=AP4sbd4BAAAA&ccb=7-5&ig_cache_key=MzU3NTg4MjEzMTMxNDQxMzMwMg%3D%3D.3-ccb7-5&oh=00_AYBgAWr5xyfZHscm7WRTmhf6XTLnbAZyUBeXcmMqJ5ZNCg&oe=67C4C6B0&_nc_sid=7a9f4b",
            "height": 569,
            "width": 320
        },
        {
            "url": "https://scontent-atl3-1.cdninstagram.com/v/t51.29350-15/481405191_1156684699194992_5691024182121159272_n.jpg?stp=dst-jpg_e15_p240x240_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi4xMDgweDE5MjAuc2RyLmYyOTM1MC5kZWZhdWx0X2NvdmVyX2ZyYW1lIn0&_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_cat=108&_nc_oc=Q6cZ2AHMNEweEx-b52hp9Pso8OLBvucTpk_GZVez6rzyfx4_zHASkuwWtPjrABooK-vwGtk&_nc_ohc=Jy3QMNOHgl0Q7kNvgHficNx&_nc_gid=e2172a74f32d4e8c9de6652b970f8b76&edm=AP4sbd4BAAAA&ccb=7-5&ig_cache_key=MzU3NTg4MjEzMTMxNDQxMzMwMg%3D%3D.3-ccb7-5&oh=00_AYDNNYGqzgDxO7mBFYAznMTjvaYAULCRs6qmEXt4eCN23w&oe=67C4C6B0&_nc_sid=7a9f4b",
            "height": 427,
            "width": 240
        },
        {
            "url": "https://scontent-atl3-1.cdninstagram.com/v/t51.29350-15/481405191_1156684699194992_5691024182121159272_n.jpg?stp=c0.420.1080.1080a_dst-jpg_e15_fr_s1080x1080_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi4xMDgweDE5MjAuc2RyLmYyOTM1MC5kZWZhdWx0X2NvdmVyX2ZyYW1lIn0&_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_cat=108&_nc_oc=Q6cZ2AHMNEweEx-b52hp9Pso8OLBvucTpk_GZVez6rzyfx4_zHASkuwWtPjrABooK-vwGtk&_nc_ohc=Jy3QMNOHgl0Q7kNvgHficNx&_nc_gid=e2172a74f32d4e8c9de6652b970f8b76&edm=AP4sbd4BAAAA&ccb=7-5&ig_cache_key=MzU3NTg4MjEzMTMxNDQxMzMwMg%3D%3D.3-ccb7-5&oh=00_AYCQu0VMaELc3DXyRf5xNFmLuG__mAG8Jau0I4GpOCVWKQ&oe=67C4C6B0&_nc_sid=7a9f4b",
            "height": 608,
            "width": 608
        },
        {
            "url": "https://scontent-atl3-1.cdninstagram.com/v/t51.29350-15/481405191_1156684699194992_5691024182121159272_n.jpg?stp=c0.420.1080.1080a_dst-jpg_e35_s750x750_sh0.08_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi4xMDgweDE5MjAuc2RyLmYyOTM1MC5kZWZhdWx0X2NvdmVyX2ZyYW1lIn0&_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_cat=108&_nc_oc=Q6cZ2AHMNEweEx-b52hp9Pso8OLBvucTpk_GZVez6rzyfx4_zHASkuwWtPjrABooK-vwGtk&_nc_ohc=Jy3QMNOHgl0Q7kNvgHficNx&_nc_gid=e2172a74f32d4e8c9de6652b970f8b76&edm=AP4sbd4BAAAA&ccb=7-5&ig_cache_key=MzU3NTg4MjEzMTMxNDQxMzMwMg%3D%3D.3-ccb7-5&oh=00_AYBOElBzJWgsohJ70fD6I6R5FeqVFLAxcx1sUBrrKf8J4w&oe=67C4C6B0&_nc_sid=7a9f4b",
            "height": 422,
            "width": 422
        },
        {
            "url": "https://scontent-atl3-1.cdninstagram.com/v/t51.29350-15/481405191_1156684699194992_5691024182121159272_n.jpg?stp=c0.420.1080.1080a_dst-jpg_e35_s640x640_sh0.08_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi4xMDgweDE5MjAuc2RyLmYyOTM1MC5kZWZhdWx0X2NvdmVyX2ZyYW1lIn0&_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_cat=108&_nc_oc=Q6cZ2AHMNEweEx-b52hp9Pso8OLBvucTpk_GZVez6rzyfx4_zHASkuwWtPjrABooK-vwGtk&_nc_ohc=Jy3QMNOHgl0Q7kNvgHficNx&_nc_gid=e2172a74f32d4e8c9de6652b970f8b76&edm=AP4sbd4BAAAA&ccb=7-5&ig_cache_key=MzU3NTg4MjEzMTMxNDQxMzMwMg%3D%3D.3-ccb7-5&oh=00_AYDE3DupprbWGuZsiNIGN-WeSJr_S8RuynTbwaQXixDzFw&oe=67C4C6B0&_nc_sid=7a9f4b",
            "height": 360,
            "width": 360
        },
        {
            "url": "https://scontent-atl3-1.cdninstagram.com/v/t51.29350-15/481405191_1156684699194992_5691024182121159272_n.jpg?stp=c0.420.1080.1080a_dst-jpg_e15_s480x480_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi4xMDgweDE5MjAuc2RyLmYyOTM1MC5kZWZhdWx0X2NvdmVyX2ZyYW1lIn0&_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_cat=108&_nc_oc=Q6cZ2AHMNEweEx-b52hp9Pso8OLBvucTpk_GZVez6rzyfx4_zHASkuwWtPjrABooK-vwGtk&_nc_ohc=Jy3QMNOHgl0Q7kNvgHficNx&_nc_gid=e2172a74f32d4e8c9de6652b970f8b76&edm=AP4sbd4BAAAA&ccb=7-5&ig_cache_key=MzU3NTg4MjEzMTMxNDQxMzMwMg%3D%3D.3-ccb7-5&oh=00_AYAIv2eMxVniFBEtCOHK2XmjFRN6ypCHW2QGMe2kKemfHg&oe=67C4C6B0&_nc_sid=7a9f4b",
            "height": 270,
            "width": 270
        },
        {
            "url": "https://scontent-atl3-1.cdninstagram.com/v/t51.29350-15/481405191_1156684699194992_5691024182121159272_n.jpg?stp=c0.420.1080.1080a_dst-jpg_e15_s320x320_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi4xMDgweDE5MjAuc2RyLmYyOTM1MC5kZWZhdWx0X2NvdmVyX2ZyYW1lIn0&_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_cat=108&_nc_oc=Q6cZ2AHMNEweEx-b52hp9Pso8OLBvucTpk_GZVez6rzyfx4_zHASkuwWtPjrABooK-vwGtk&_nc_ohc=Jy3QMNOHgl0Q7kNvgHficNx&_nc_gid=e2172a74f32d4e8c9de6652b970f8b76&edm=AP4sbd4BAAAA&ccb=7-5&ig_cache_key=MzU3NTg4MjEzMTMxNDQxMzMwMg%3D%3D.3-ccb7-5&oh=00_AYCNvKX1F7KTIUY5dKV7X2NDfzM3wvdbxsngDxd6BKcEzA&oe=67C4C6B0&_nc_sid=7a9f4b",
            "height": 180,
            "width": 180
        },
        {
            "url": "https://scontent-atl3-1.cdninstagram.com/v/t51.29350-15/481405191_1156684699194992_5691024182121159272_n.jpg?stp=c0.420.1080.1080a_dst-jpg_e15_s240x240_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi4xMDgweDE5MjAuc2RyLmYyOTM1MC5kZWZhdWx0X2NvdmVyX2ZyYW1lIn0&_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_cat=108&_nc_oc=Q6cZ2AHMNEweEx-b52hp9Pso8OLBvucTpk_GZVez6rzyfx4_zHASkuwWtPjrABooK-vwGtk&_nc_ohc=Jy3QMNOHgl0Q7kNvgHficNx&_nc_gid=e2172a74f32d4e8c9de6652b970f8b76&edm=AP4sbd4BAAAA&ccb=7-5&ig_cache_key=MzU3NTg4MjEzMTMxNDQxMzMwMg%3D%3D.3-ccb7-5&oh=00_AYDBFSp_3Tb9dc1SrrIugo7mg19FBfe0RQF-w_2kDQmGEA&oe=67C4C6B0&_nc_sid=7a9f4b",
            "height": 135,
            "width": 135
        },
        {
            "url": "https://scontent-atl3-1.cdninstagram.com/v/t51.29350-15/481405191_1156684699194992_5691024182121159272_n.jpg?stp=c0.420.1080.1080a_dst-jpg_e15_s150x150_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi4xMDgweDE5MjAuc2RyLmYyOTM1MC5kZWZhdWx0X2NvdmVyX2ZyYW1lIn0&_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_cat=108&_nc_oc=Q6cZ2AHMNEweEx-b52hp9Pso8OLBvucTpk_GZVez6rzyfx4_zHASkuwWtPjrABooK-vwGtk&_nc_ohc=Jy3QMNOHgl0Q7kNvgHficNx&_nc_gid=e2172a74f32d4e8c9de6652b970f8b76&edm=AP4sbd4BAAAA&ccb=7-5&ig_cache_key=MzU3NTg4MjEzMTMxNDQxMzMwMg%3D%3D.3-ccb7-5&oh=00_AYCZrxIR1-w9ZwLi2PYkYC1Ct0IF6OQaZX4hu1NpZ1jftw&oe=67C4C6B0&_nc_sid=7a9f4b",
            "height": 84,
            "width": 84
        }
    ],
    "video_versions": [
        {
            "width": 480,
            "height": 853,
            "url": "https://scontent-atl3-1.cdninstagram.com/o1/v/t16/f2/m86/AQPeJYN9vB9xWsNPNnmjwT1FklC8-mj_F_jsVssIuaGH8W2zB2rre6-xBHCvv5cIMbsb_HTRVjrHVSpfnacjgYUmhl9tsn0m49BMNFo.mp4?stp=dst-mp4&efg=eyJxZV9ncm91cHMiOiJbXCJpZ193ZWJfZGVsaXZlcnlfdnRzX290ZlwiXSIsInZlbmNvZGVfdGFnIjoidnRzX3ZvZF91cmxnZW4uY2xpcHMuYzIuNzIwLmJhc2VsaW5lIn0&_nc_cat=103&vs=28475683022080276_1907084054&_nc_vs=HBksFQIYUmlnX3hwdl9yZWVsc19wZXJtYW5lbnRfc3JfcHJvZC83QjRGRDkyRTIyRjY3QTQ0MTdBREY1NDQ2MEU3QjU5RV92aWRlb19kYXNoaW5pdC5tcDQVAALIAQAVAhg6cGFzc3Rocm91Z2hfZXZlcnN0b3JlL0dGc1RzeHpKUXU4NFN6TUNBRkpIT1JjTlVFSTVicV9FQUFBRhUCAsgBACgAGAAbABUAACa694L417jEQBUCKAJDMywXQGCtmZmZmZoYEmRhc2hfYmFzZWxpbmVfMV92MREAdf4HAA%3D%3D&_nc_rid=e2172468a4&ccb=9-4&oh=00_AYAw6RNPVKLUeCNkY1jbRn2SoulhZGZqL3DQ4q0SW_BSJw&oe=67C0B55A&_nc_sid=7a9f4b",
            "type": 101
        },
        {
            "width": 480,
            "height": 853,
            "url": "https://scontent-atl3-1.cdninstagram.com/o1/v/t16/f2/m86/AQPeJYN9vB9xWsNPNnmjwT1FklC8-mj_F_jsVssIuaGH8W2zB2rre6-xBHCvv5cIMbsb_HTRVjrHVSpfnacjgYUmhl9tsn0m49BMNFo.mp4?stp=dst-mp4&efg=eyJxZV9ncm91cHMiOiJbXCJpZ193ZWJfZGVsaXZlcnlfdnRzX290ZlwiXSIsInZlbmNvZGVfdGFnIjoidnRzX3ZvZF91cmxnZW4uY2xpcHMuYzIuNzIwLmJhc2VsaW5lIn0&_nc_cat=103&vs=28475683022080276_1907084054&_nc_vs=HBksFQIYUmlnX3hwdl9yZWVsc19wZXJtYW5lbnRfc3JfcHJvZC83QjRGRDkyRTIyRjY3QTQ0MTdBREY1NDQ2MEU3QjU5RV92aWRlb19kYXNoaW5pdC5tcDQVAALIAQAVAhg6cGFzc3Rocm91Z2hfZXZlcnN0b3JlL0dGc1RzeHpKUXU4NFN6TUNBRkpIT1JjTlVFSTVicV9FQUFBRhUCAsgBACgAGAAbABUAACa694L417jEQBUCKAJDMywXQGCtmZmZmZoYEmRhc2hfYmFzZWxpbmVfMV92MREAdf4HAA%3D%3D&_nc_rid=e2172468a4&ccb=9-4&oh=00_AYAw6RNPVKLUeCNkY1jbRn2SoulhZGZqL3DQ4q0SW_BSJw&oe=67C0B55A&_nc_sid=7a9f4b",
            "type": 103
        },
        {
            "width": 480,
            "height": 853,
            "url": "https://scontent-atl3-1.cdninstagram.com/o1/v/t16/f2/m86/AQPeJYN9vB9xWsNPNnmjwT1FklC8-mj_F_jsVssIuaGH8W2zB2rre6-xBHCvv5cIMbsb_HTRVjrHVSpfnacjgYUmhl9tsn0m49BMNFo.mp4?stp=dst-mp4&efg=eyJxZV9ncm91cHMiOiJbXCJpZ193ZWJfZGVsaXZlcnlfdnRzX290ZlwiXSIsInZlbmNvZGVfdGFnIjoidnRzX3ZvZF91cmxnZW4uY2xpcHMuYzIuNzIwLmJhc2VsaW5lIn0&_nc_cat=103&vs=28475683022080276_1907084054&_nc_vs=HBksFQIYUmlnX3hwdl9yZWVsc19wZXJtYW5lbnRfc3JfcHJvZC83QjRGRDkyRTIyRjY3QTQ0MTdBREY1NDQ2MEU3QjU5RV92aWRlb19kYXNoaW5pdC5tcDQVAALIAQAVAhg6cGFzc3Rocm91Z2hfZXZlcnN0b3JlL0dGc1RzeHpKUXU4NFN6TUNBRkpIT1JjTlVFSTVicV9FQUFBRhUCAsgBACgAGAAbABUAACa694L417jEQBUCKAJDMywXQGCtmZmZmZoYEmRhc2hfYmFzZWxpbmVfMV92MREAdf4HAA%3D%3D&_nc_rid=e2172468a4&ccb=9-4&oh=00_AYAw6RNPVKLUeCNkY1jbRn2SoulhZGZqL3DQ4q0SW_BSJw&oe=67C0B55A&_nc_sid=7a9f4b",
            "type": 102
        }
    ],
    "carousel_media_count": null,
    "carousel_media": null,
    "coauthor_producers": [],
    "date": "2025-02-25T16:16:18.000Z",
    "crawled_at": "2025-02-26T09:38:21.497Z"
}
```

## Limitations

**No-login-cookie mode**: This actor runs without a logged-in session cookie, so some information is only available when logged in.