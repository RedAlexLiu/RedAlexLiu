# When a motorcycle seat becomes a chair

[中文笔记](#中文笔记) · [Profile](https://github.com/RedAlexLiu)

I compared greedy decoding with a visual entropy intervention on GRIT-3B in Colab. I kept the same eight COCO images and prompts across both methods. One motorcycle photo made me look more closely at how the evaluator counted hallucinations.

## Following one prediction

CHAIR checks mentions of objects in a caption against reference objects for the image. To do that, it maps different words to a common object category. In this example, the word *seat* referred to part of a motorcycle.

| What I checked | Greedy decoding | Visual entropy intervention |
| :--- | :--- | :--- |
| Caption detail | Mentions the black seat | Omits the seat |
| Evaluator | Maps `seat` to `chair` and flags it | Finds no mention to flag |
| Image check | The motorcycle has a black seat | A correct detail is missing |

The score improved because the second caption avoided a false positive. In an eight-image run, changing the verdict on just one caption moves the fraction of flagged captions by **12.5 percentage points**.

For a follow-up, I would annotate visible details before reading either caption, then count both unsupported claims and correctly described details. That would let me check whether a decoding change reduces errors while preserving information.

## 中文笔记

我在 Colab 上用 GRIT-3B 做了一次解码对照实验。两组使用相同的 8 张 COCO 图像和提示词，一组每步选择得分最高的词，另一组根据视觉熵调整候选词得分。我想知道，评分改善时，模型具体改对了什么？

逐图核对时，我发现了一张摩托车照片。原始描述提到了黑色坐垫，评测程序把 `seat` 归到 `chair`，于是判定模型凭空描述了一把椅子。对照原图，黑色坐垫确实存在。干预后的描述省略了坐垫，误报随之消失，读者也少知道了一个正确细节。

在这组样本里，只要一张图的判定改变，被标记的描述占比就会变化 **12.5 个百分点**。下一步我想先看图标出可见细节，再分别统计两种描述各自说错了什么、保留了多少正确细节。

**References** · [MCoT paper](https://arxiv.org/abs/2603.27201) · [Authors' implementation](https://github.com/ASGO-MM-Lab/MCoT-hallucination)
