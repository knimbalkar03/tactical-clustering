# Tactical Clustering — Possession Styles at WC 2022

Unsupervised clustering of individual possession chains across all 64 games / 32 teams of the FIFA World Cup 2022, using StatsBomb's open event data. Rather than clustering whole teams into rigid categories, this clusters at the possession level — so a single team can show a mix of styles depending on game state and opponent.

## Method
- Possessions defined using StatsBomb's native `possession` event tagging, filtered to remove possessions with fewer than 3 events (dead-ball resets, immediate turnovers with no tactical signal)
- Features per possession: event count, directness (net displacement / total distance traveled), total distance, and whether the possession reached the attacking third
- Verified StatsBomb coordinates are team-relative (not tied to physical pitch ends) before using raw x-coordinates for the final-third feature
- K-means with k chosen via silhouette score sweep (k=4 selected, silhouette = 0.52)
- Validated cluster separation visually via PCA projection (81.3% variance explained in 2 components)

## Clusters found
1. **Buildup (succeeds)** — moderate length, low directness, reaches final third 100% of the time. The dominant pattern (57% of all possessions).
2. **Buildup (stalls)** — similar shape to (1), but never reaches the final third — buildup that gets shut down.
3. **Direct/Counter** — short, highly direct sequences (avg directness 0.82), reaches final third only 58.5% of the time.
4. **Sustained possession** — long, highly circuitous sequences (avg 61 events), reaches final third 99.4% of the time. Spain's signature pattern (28.7% of their possessions fall here, the highest of any team).

## What's here
- `01_tactical_clustering.ipynb` — full analysis notebook
- `outputs/possessions_with_features.parquet` — the engineered feature set (10,275 possessions)
- `outputs/pca_clusters.png` — PCA validation plot
- `outputs/team_style_breakdown.png` — all 32 teams' style breakdown


ls
ls

cat > README.md << 'EOF'
# Tactical Clustering — Possession Styles at WC 2022

Unsupervised clustering of individual possession chains across all 64 games / 32 teams of the FIFA World Cup 2022, using StatsBomb's open event data. Rather than clustering whole teams into rigid categories, this clusters at the possession level — so a single team can show a mix of styles depending on game state and opponent.

## Method
- Possessions defined using StatsBomb's native `possession` event tagging, filtered to remove possessions with fewer than 3 events (dead-ball resets, immediate turnovers with no tactical signal)
- Features per possession: event count, directness (net displacement / total distance traveled), total distance, and whether the possession reached the attacking third
- Verified StatsBomb coordinates are team-relative (not tied to physical pitch ends) before using raw x-coordinates for the final-third feature
- K-means with k chosen via silhouette score sweep (k=4 selected, silhouette = 0.52)
- Validated cluster separation visually via PCA projection (81.3% variance explained in 2 components)

## Clusters found
1. **Buildup (succeeds)** — moderate length, low directness, reaches final third 100% of the time. The dominant pattern (57% of all possessions).
2. **Buildup (stalls)** — similar shape to (1), but never reaches the final third — buildup that gets shut down.
3. **Direct/Counter** — short, highly direct sequences (avg directness 0.82), reaches final third only 58.5% of the time.
4. **Sustained possession** — long, highly circuitous sequences (avg 61 events), reaches final third 99.4% of the time. Spain's signature pattern (28.7% of their possessions fall here, the highest of any team).

## What's here
- `01_tactical_clustering.ipynb` — full analysis notebook
- `outputs/possessions_with_features.parquet` — the engineered feature set (10,275 possessions)
- `outputs/pca_clusters.png` — PCA validation plot
- `outputs/team_style_breakdown.png` — all 32 teams' style breakdown


ls
