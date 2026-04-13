# 🎥 YouTube Trending Videos — SQL Analytics Project

**Author:** Rohan Kumar Jha  
**Tools Used:** MySQL Command Line Client, MySQL Workbench  
**Dataset:** [YouTube Trending Videos (GB Region)(Kaggle)](https://www.kaggle.com/datasets/datasnaek/youtube-new?select=GBvideos.csv)

---

## 📌 1. Project Overview

This project analyzes the **YouTube Trending Videos (GB)** dataset using SQL to explore trending patterns, engagement metrics, creator performance, category behavior, and metadata relationships.

**Skills Demonstrated:**
- SQL data import using command line
- Data validation in MySQL Workbench
- Social media analytics
- Trend analysis
- Engagement analysis (likes, dislikes, comments)
- Advanced SQL techniques (window functions, string parsing, feature engineering)
- Clean, structured reporting

> This project is designed for portfolio use and interview discussions.

---

## 📦 2. Dataset Description

The dataset contains trending YouTube videos from the **United Kingdom (GB)** region. Each row represents a video that appeared on the trending list.

| Column Name | Description |
|---|---|
| `video_id` | Unique identifier |
| `trending_date` | Date when the video trended |
| `title` | Video title |
| `channel_title` | Creator's channel |
| `category_id` | YouTube category code |
| `publish_time` | When the video was published |
| `tags` | Tags associated with the video |
| `views` | Total views |
| `likes` | Total likes |
| `dislikes` | Total dislikes |
| `comment_count` | Number of comments |
| `thumbnail_link` | Thumbnail URL |
| `comments_disabled` | Whether comments were disabled |
| `ratings_disabled` | Whether likes/dislikes were disabled |
| `video_error_or_removed` | Whether the video was removed |
| `description` | Video description |

**Why this dataset is valuable:**
- Real-world social media analytics
- Rich engagement metrics
- Perfect for trend analysis
- Ideal for SQL + data science style queries
- Allows exploration of creator performance and content behavior

---

## 🧱 3. Database & Table Creation

```sql
-- Create database
CREATE DATABASE youtube;
USE youtube;

-- Create table
CREATE TABLE trending_videos (
  video_id                VARCHAR(50),
  trending_date           VARCHAR(20),
  title                   TEXT,
  channel_title           VARCHAR(255),
  category_id             INT,
  publish_time            VARCHAR(50),
  tags                    TEXT,
  views                   BIGINT,
  likes                   BIGINT,
  dislikes                BIGINT,
  comment_count           BIGINT,
  thumbnail_link          TEXT,
  comments_disabled       VARCHAR(10),
  ratings_disabled        VARCHAR(10),
  video_error_or_removed  VARCHAR(10),
  description             TEXT
);
```

---

## 🖥️ 4. Importing the Dataset Using CMD

Move the CSV to:
```
C:\Users\itsro\Desktop\GB.csv
```

```sql
USE youtube;

LOAD DATA LOCAL INFILE 'C:\\Users\\itsro\\Desktop\\GB.csv'
INTO TABLE trending_videos
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;
```

---

## 🔍 5. Data Validation in MySQL Workbench

```sql
-- Display first 5 rows
SELECT * FROM trending_videos LIMIT 5;

-- Count total rows
SELECT COUNT(*) FROM trending_videos;
```

---

## 📘 6. Basic SQL Analysis (10 Tasks)

#### 1. Most viewed videos
```sql
SELECT title, channel_title, views
FROM trending_videos
ORDER BY views DESC
LIMIT 10;
```

#### 2. Most liked videos
```sql
SELECT title, channel_title, likes
FROM trending_videos
ORDER BY likes DESC
LIMIT 10;
```

#### 3. Most disliked videos
```sql
SELECT title, channel_title, dislikes
FROM trending_videos
ORDER BY dislikes DESC
LIMIT 10;
```

#### 4. Channels with the most trending videos
```sql
SELECT channel_title, COUNT(*) AS total_trending
FROM trending_videos
GROUP BY channel_title
ORDER BY total_trending DESC
LIMIT 10;
```

#### 5. Videos with disabled comments
```sql
SELECT *
FROM trending_videos
WHERE comments_disabled = 'True';
```

#### 6. Videos with disabled ratings
```sql
SELECT *
FROM trending_videos
WHERE ratings_disabled = 'True';
```

#### 7. Category-wise video count
```sql
SELECT category_id, COUNT(*) AS total_videos
FROM trending_videos
GROUP BY category_id
ORDER BY total_videos DESC;
```

#### 8. Average views per category
```sql
SELECT category_id, AVG(views) AS avg_views
FROM trending_videos
GROUP BY category_id
ORDER BY avg_views DESC;
```

#### 9. Videos with the highest comment count
```sql
SELECT title, channel_title, comment_count
FROM trending_videos
ORDER BY comment_count DESC
LIMIT 10;
```

#### 10. Videos trending multiple times
```sql
SELECT video_id, COUNT(*) AS times_trended
FROM trending_videos
GROUP BY video_id
HAVING COUNT(*) > 1
ORDER BY times_trended DESC;
```

---

## 🔥 7. Advanced SQL Analysis (15 Tasks)

#### 1. Engagement ratio (likes + comments) per view
```sql
SELECT title, channel_title,
  (likes + comment_count) / views AS engagement_ratio
FROM trending_videos
ORDER BY engagement_ratio DESC;
```

#### 2. Like-to-dislike ratio
```sql
SELECT title, channel_title,
  likes / NULLIF(dislikes, 0) AS like_dislike_ratio
FROM trending_videos
ORDER BY like_dislike_ratio DESC;
```

#### 3. Extract publish year
```sql
SELECT title, channel_title,
  SUBSTRING(publish_time, 1, 4) AS publish_year
FROM trending_videos;
```

#### 4. Trending delay (days between publish and trending)
```sql
SELECT title, channel_title,
  DATEDIFF(
    STR_TO_DATE(trending_date, '%y.%d.%m'),
    DATE(publish_time)
  ) AS days_to_trend
FROM trending_videos;
```

#### 5. Most common tags
```sql
SELECT tags, COUNT(*) AS frequency
FROM trending_videos
GROUP BY tags
ORDER BY frequency DESC;
```

#### 6. Videos with more dislikes than likes
```sql
SELECT *
FROM trending_videos
WHERE dislikes > likes;
```

#### 7. Category-wise average engagement
```sql
SELECT category_id,
  AVG(likes) AS avg_likes,
  AVG(dislikes) AS avg_dislikes,
  AVG(comment_count) AS avg_comments
FROM trending_videos
GROUP BY category_id;
```

#### 8. Most active upload day (based on publish_time)
```sql
SELECT DAYNAME(publish_time) AS day_of_week,
  COUNT(*) AS uploads
FROM trending_videos
GROUP BY day_of_week
ORDER BY uploads DESC;
```

#### 9. Most active trending day
```sql
SELECT DAYNAME(STR_TO_DATE(trending_date, '%y.%d.%m')) AS trending_day,
  COUNT(*) AS total
FROM trending_videos
GROUP BY trending_day
ORDER BY total DESC;
```

#### 10. Videos with the longest descriptions
```sql
SELECT title, channel_title, LENGTH(description) AS description_length
FROM trending_videos
ORDER BY description_length DESC
LIMIT 10;
```

#### 11. Videos with the shortest descriptions
```sql
SELECT title, channel_title, LENGTH(description) AS description_length
FROM trending_videos
ORDER BY description_length ASC
LIMIT 10;
```

#### 12. Videos with the most tags
```sql
SELECT title, channel_title,
  LENGTH(tags) - LENGTH(REPLACE(tags, '|', '')) + 1 AS tag_count
FROM trending_videos
ORDER BY tag_count DESC;
```

#### 13. Creator consistency (videos trending multiple times)
```sql
SELECT channel_title,
  COUNT(DISTINCT video_id) AS unique_trending_videos
FROM trending_videos
GROUP BY channel_title
ORDER BY unique_trending_videos DESC;
```

#### 14. Category popularity over time
```sql
SELECT category_id, trending_date, COUNT(*) AS total
FROM trending_videos
GROUP BY category_id, trending_date
ORDER BY trending_date;
```

#### 15. Engagement score (custom metric)
```sql
SELECT title, channel_title,
  (likes * 0.6 + comment_count * 0.3 + views * 0.1) AS engagement_score
FROM trending_videos
ORDER BY engagement_score DESC;
```

---

## 🏁 8. Conclusion

This YouTube SQL project provides a comprehensive analysis of trending video behavior in the GB region.

**Through this project, we explored:**
- Engagement metrics (likes, dislikes, comments)
- Trending patterns & multi-day trending behavior
- Creator performance & consistency
- Category behavior over time
- Tag analysis
- Publish vs trending delays
- Description length patterns

**SQL capabilities demonstrated:**
- Data import & validation
- Aggregations and grouping
- Window functions
- String manipulation
- Feature engineering
- Analytical storytelling
