# Quantization GGUF — SmolVLM2-2.2B-Instruct

## Outils et versions
- llama.cpp : build b13032 (commit 845648f8a), binaires Windows CUDA 12.4
- Code source llama.cpp (convert_hf_to_gguf.py) : même version (b13032)
- Poids de départ : HuggingFaceTB/SmolVLM2-2.2B-Instruct (officiels, F32)
- Matériel : RTX 4070 Laptop 8 Go, Windows 11

## Étapes
1. Conversion HF → GGUF F16 (changement de format, pas de quantization) :
   - LLM : `python convert_hf_to_gguf.py models/smolvlm2-hf --outtype f16 --outfile models/smolvlm2-f16.gguf`
   - Vision (mmproj) : même commande + `--mmproj` → `models/mmproj-smolvlm2-f16.gguf`
2. Quantization du LLM avec `llama-quantize` :
   - `llama-quantize models/smolvlm2-f16.gguf models/smolvlm2-Q8_0.gguf Q8_0`
   - idem avec Q4_K_M et Q4_0
3. Le mmproj (encodeur de vision + projecteur) est gardé en F16 pour toutes les versions

## Méthodes
| Version | Principe |
|---|---|
| Q8_0   | Blocs de 32 poids, 1 échelle F16 par bloc, symétrique, entiers 8 bits |
| Q4_0   | Blocs de 32 poids, 1 échelle F16 par bloc, symétrique, entiers 4 bits |
| Q4_K_M | Super-blocs de 256 (8 sous-blocs de 32), échelle + minimum par sous-bloc (asymétrique), couches sensibles en Q6_K |

## Tailles mesurées
LLM = 1,81 milliard de poids (3 627 118 688 octets en F16 / 2)

| Version | Taille LLM | Bits/poids | Compression vs F16 | Total avec mmproj F16 (0,87 Go) |
|---|---|---|---|---|
| F16    | 3,63 Go | 16,0 | ×1   | 4,50 Go |
| Q8_0   | 1,93 Go | 8,50 | ×1,9 | 2,80 Go |
| Q4_K_M | 1,11 Go | 4,91 | ×3,3 | 1,98 Go |
| Q4_0   | 1,05 Go | 4,62 | ×3,5 | 1,92 Go |

## Observations
- Q8_0 = 8,5 bits/poids : conforme à la théorie (32 × 8 bits + échelle F16 par bloc de 32)
- Q4_K_M > 4,5 bits : couches sensibles gardées en Q6_K
- Q4_0 = 4,62 bits (> 4,5) : certaines matrices sensibles (couche de sortie) gardées en plus haute précision
- Q4_K_M seulement 6 % plus gros que Q4_0 → à comparer en qualité
- Mon mmproj F16 découpe l'image en 13 tuiles (27 morceaux) contre ≈ 3 pour le mmproj de ggml-org
  → mêmes réglages que la référence BF16 (Hugging Face) ; piste d'amélioration : moins de tuiles
- Le mmproj F16 (0,87 Go) ≈ 45 % du total en 4 bits → piste : mmproj en Q8_0

## Faisabilité iPhone 12 Pro (≈ 3 à 4 Go utilisables par app)
| Version | Modèle + mmproj | + calcul (≈ 0,5 Go) | iPhone |
|---|---|---|---|
| F16    | 4,50 Go | ≈ 5,0 Go | ❌ |
| Q8_0   | 2,80 Go | ≈ 3,3 Go | ⚠️ juste |
| Q4_K_M | 1,98 Go | ≈ 2,5 Go | ✅ |
| Q4_0   | 1,92 Go | ≈ 2,4 Go | ✅ |

## Tests rapides (tasse rouge, img07, mmproj F16, -ngl 99)
- Q8_0   : « The mug is red. » ✅ (identique à la référence BF16)
- Q4_K_M : « Red » ✅ (correct, formulation différente de la référence)
- Q4_0   : « The mug is red. » ✅ (identique)
- Encodage de l'image : ≈ 0,45 s (13 tuiles), identique pour les 3 versions