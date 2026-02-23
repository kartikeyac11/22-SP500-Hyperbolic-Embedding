# 22 - SP500 Hyperbolic Embedding

## Overview
Embeds the **S&P 500 asset correlation structure in hyperbolic (Poincaré disk) space**. Exploits the natural correspondence between hierarchical tree structures and negatively curved hyperbolic geometry to visualize and encode multi-scale market relationships.

## Files
| File | Description |
|------|-------------|
| `sp500_hyperbolic_*.py` | Multiple hyperbolic embedding scripts (18–25 KB each) |
| `sp500_*.py` | Supporting analysis scripts |
| `*.png` | Outputs: clustering, embeddings, dendrograms, Poincaré disk plots |

## Method

### Data
- Downloads weekly S&P 500 returns for the top ~50 stocks by market cap
- Computes Pearson correlation matrix of log returns

### Correlation → Hyperbolic Distance
Converts correlation to an ultrametric distance compatible with hyperbolic geometry:
```
d_ij = sqrt((1 - ρ_ij) / 2)
```

### Hierarchical Clustering
- Single-linkage, Ward, and complete-linkage methods compared
- Dendrogram provides the tree structure for embedding

### Poincaré Disk Embedding
- Maps the dendrogram into the Poincaré disk model of hyperbolic space
- Parent nodes are placed closer to the disk center; leaves near the boundary
- Hyperbolic geodesics connect related assets

### Visualizations
- Poincaré disk with assets colored by market sector
- Dendrogram comparison across linkage methods
- Embedding stability analysis

## Outputs
| Output | Description |
|--------|-------------|
| Poincaré disk | Hyperbolic embedding of S&P 500 assets |
| Dendrogram | Asset hierarchy from clustering |
| Comparison | Ward vs. single vs. complete linkage |

## Dependencies
- `numpy`
- `pandas`
- `scipy`
- `matplotlib`
- `yfinance`

## Usage
```bash
python sp500_hyperbolic_embedding.py  # (or appropriate script name)
```
