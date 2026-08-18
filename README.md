# Calibrate

One of the Spotify features I love most are playlists. Instead of listening to songs individually, how great is it to be able to group songs by vibe, genre, or any other thing imaginable and listen to them?

This project takes this feature one step further. Given a seed track or playlist, it allows users to run **calibrations** of the input track or playlist to create their own playlists, unique to their own song libraries. If the input is an energetic house song, it gives users a playlist of equally energetic and danceable tracks from their own libraries. If the input is a more relaxed country playlist, it outputs a playlist of highly acoustic, lively songs.

Spotify lets you share playlists. Calibrate lets you share presets.

## Learning Objectives

**Data Science & Engineering** - data ingestion, cleaning, EDA, feature engineering, and writing reproducible data artifacts for later use.

**Recommendation Systems** - ranking songs in a scaled multi-dimensional space with weighted distance, playlist centroids as queries and genre as a filter / boost.

**Backend Engineering** - fastAPI + SQLite for search, scoring and saved calibrations; spotify ID joins.

**Product Design** - calibration as a shareable music function (not a playlist); library vs catalog candidate song sets; constraints and weights. frontend is out of scope as a learning goal for this project.

## Why This App Exists

Many applications currently allow users to play songs, share them and even get recommendations. This app uniquely gives users direct control over which features most heavily influence their recommendations (the calibration), and sharing these settings allows other users to create playlists of the same vibe but unique to their own tastes. For each recommended song, users can see which features influenced their selection most.

## Data

The main data source for this project is `https://www.kaggle.com/datasets/amitanshjoshi/spotify-1million-tracks`, which contains roughly 1.16M songs, their metadata and audio features, pulled from the Spotify API before the feature was discontinued.

Therefore, this app does NOT call the Spotify API to retrieve audio features or recommendations. We use it instead for identity, user playlists, song playing and exporting.

The effective song bank for user U is `spotify_ids ∩ dataset_track_ids`. We always show match rate (e.g. 512 / 780 liked songs are in Calibrate). If the resulting bank is too small, we automatically fill in more songs based on the existing input.

## Product Loop

Tune a calibration → run on song bank or a playlist → save/share → open in Spotify (URI). Optional later: export playlist, Web Playback SDK (Premium).

The v1 UX will include: Home (seed search, recent lenses, connect Spotify) → Calibrate (seed + sliders + constraints + live top-k) → Run (library / playlist / catalog) → playlist sculptor (generate N, lock/remove/reshuffle) → share/fork.

SQLite + local storage will be used for persistence (for now).
