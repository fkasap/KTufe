# KTüfe haftalık özet — 28.12.2026

| Bölge              | Son 7 gün   | 2026-12 ay-içi   | Yıllık        |
|:-------------------|:------------|:-----------------|:--------------|
| İstanbul           | -1.11%      | +1.38%           | 12 ay dolmadı |
| Ankara             | -1.11%      | +1.39%           | 12 ay dolmadı |
| Türkiye (birleşik) | -1.11%      | +1.38%           | 12 ay dolmadı |

- Kapsam (bugün fiyatlanan SKU): {'ankara': 102, 'istanbul': 102}
- Ağırlık kaynağı: {'tuik_duzey5': 38, 'tuik_anagrup_artik': 9}
- Türkiye birleşimi payları: {'istanbul': 0.7, 'ankara': 0.3}

## İstanbul — son 7 güne en büyük katkılar (puan)

|   item |   agirlik_% |   degisim_% |   katki_puan |
|-------:|------------:|------------:|-------------:|
|  01172 |        1.33 |        4.02 |         0.05 |
|  07221 |        1.39 |        3.72 |         0.05 |
|  01125 |        0.24 |       18.48 |         0.04 |
|  07222 |        1.24 |        3.2  |         0.04 |
|  01148 |        0.6  |        4.69 |         0.03 |
|  01163 |        0.51 |        4.3  |         0.02 |
|  01113 |        3.39 |        0    |         0    |
|  01260 |        0.52 |        0    |         0    |

_Yöntem: SKU→madde Jevons, madde→manşet zincirleme Laspeyres (TÜİK 2026 ağırlıkları;
madde ağırlığı = alt sınıf ağırlığının eşit payı), aylık okuma = ayın ilk 24 gününün
geometrik ortalaması. Doğrulama kıyası: TÜİK bölgesel TÜFE (İstanbul TR10, Ankara TR51)._

## Grafikler

![KTüfe vs TÜİK](charts/TR_ktufe_vs_tuik.png)

### İstanbul

![İstanbul haftalık](charts/istanbul_anagrup_haftalik.png)
![İstanbul aylık](charts/istanbul_anagrup_aylik.png)
![İstanbul maddeler](charts/istanbul_maddeler_aylik.png)

### Ankara

![Ankara haftalık](charts/ankara_anagrup_haftalik.png)
![Ankara aylık](charts/ankara_anagrup_aylik.png)
![Ankara maddeler](charts/ankara_maddeler_aylik.png)

### Türkiye

![Türkiye haftalık](charts/TR_anagrup_haftalik.png)
![Türkiye aylık](charts/TR_anagrup_aylik.png)
