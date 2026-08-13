# Trend Intelligence

Trend Intelligence is an independent software project I'm building as an undergraduate student at New York University studying Applied Psychology and Data Science.

The project explores how consumer interests, product discussions, complaints, desired features, and other public discussion patterns change over time across online platforms.

The long-term goal is to build a system that can analyze public discussions at the topic level rather than simply summarize individual posts or comments.

The current implementation uses YouTube as its first public data source.

Reddit is being considered as the second public data source, pending approval for API access.

## Planned Reddit Use

Reddit access would be read-only.

The project would periodically collect a bounded sample of public posts and comments from a small number of explicitly configured public communities and/or search topics.

Reddit data would be used for aggregate analysis such as:

- product mentions
- recurring complaints
- desired product features
- purchase-interest signals
- topic frequency
- changes in discussion activity over time
- cross-platform topic comparison

The project would not:

- post or comment on Reddit
- vote on content
- send messages
- perform moderation actions
- build individual user profiles
- infer sensitive personal characteristics
- attempt to identify the same person across platforms
- use Reddit data to train or fine-tune an AI model

A fixed pretrained embedding model may be used for semantic similarity and topic clustering.

The production source code is maintained separately in a private repository.

## Project Status

Built as an independent undergraduate non-commercial project. Also, Reddit, if you're hiring interns, I wouldn't complain.

Any future commercial use involving Reddit data would be pursued only after obtaining the appropriate approval from Reddit.
