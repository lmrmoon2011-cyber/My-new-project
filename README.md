# OrigamiGuide: Step-by-Step Paper Folding Assistant

Final project for the Building AI course

## Summary

OrigamiGuide is an AI-assisted paper-folding companion that helps beginners follow origami and letter-folding projects step by step. It recommends models based on paper size and skill level, and gives simple checks to help catch confusing creases early.

## Background

Paper folding looks simple on paper, yet a single unclear crease can ruin a model—especially with rectangular sheets, origami letters, or multi-step stars.

Problems this idea solves:
- Static diagrams can be hard to read when a sheet is rotated or flipped mid-step.
- Beginners often pick models that don't match their paper size or experience (for example, dense modular folds on thick cardstock).
- Learners rarely know whether a mistake came from a wrong fold angle or just uneven alignment.

My personal motivation comes from folding envelope-style, heart-shaped, and star-shaped paper letters, where neat edges and proportions matter as much as the final shape. Building a guided assistant makes creative folding less frustrating for anyone starting out.

## How is it used?

A user chooses their paper dimensions (such as square origami paper or rectangular notebook/letter sheets), skill level, and goal (decor, gift, or letter fold). OrigamiGuide suggests a project, walks through one crease at a time, and lets the user upload a quick photo of their current fold to check alignment before moving on.

It is designed for:
- **Environment:** At a desk or table with good overhead lighting during craft sessions, classroom breaks, or gift prep.
- **Users:** Students, hobbyists, and gift-makers who want clear, encouraging guidance without pausing a video every five seconds.
- **Needs to keep in mind:** Plain-language directions, tolerance for minor human imperfections, and clear distinction between valley folds, mountain folds, and letter-folding creases.

*(Once you add a diagram or photo to your repo, link it here like this:)*
![Origami paper example](https://upload.wikimedia.org/wikipedia/commons/5/5e/Sleeping_cat_on_her_back.jpg)

```python
def recommend_model(paper_shape, skill_level):
    catalog = [
        {"name": "Pocket Envelope Letter", "shape": "rectangle", "level": "beginner"},
        {"name": "Origami Heart Letter", "shape": "rectangle", "level": "intermediate"},
        {"name": "Four-Pointed Star Fold", "shape": "square_or_rect", "level": "intermediate"},
    ]
    matches = [
        item["name"]
        for item in catalog
        if item["level"] == skill_level and (item["shape"] == paper_shape or item["shape"] == "square_or_rect")
    ]
    return matches or ["Pocket Envelope Letter"]

print(recommend_model("rectangle", "beginner"))
