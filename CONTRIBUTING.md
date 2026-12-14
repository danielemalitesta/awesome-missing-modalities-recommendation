# Contribution Guidelines

Thanks for helping grow this list! Contributions of any size are welcome: new papers, paper or code links, or fixes to existing entries.

## What belongs here

- Papers that **handle missing, incomplete, or noisy modalities in multimodal recommender systems**, either during training or as a model-agnostic pre-processing step.

## How to add an entry

1. Fork the repository and create a branch.
2. Add the entry to the right section of `README.md`, in this format:

   ```markdown
   | # | **Model** | [Paper Title](link-to-paper) | Venue | Year | [GitHub](link-to-code) |
   ```

   - Link the title to the official version (DOI or proceedings), or to arXiv if it is not published yet.
   - Use the common venue abbreviation (e.g., SIGIR, RecSys, ACM MM, IEEE TKDE, ACM TORS).
   - Use the model name given in the paper for the **Model** column.
   - Leave the code cell empty if no official implementation exists.
3. Keep each table **sorted by year, oldest first**, and renumber the `#` column.
4. Add a line at the top of the **🎉 News** section of `README.md`:

   ```markdown
   - [YYYY.MM]🎯[Update]: We have added MODEL (VENUE YEAR).
   ```

5. One pull request per paper or topic is preferred, so reviews stay easy.
6. Check that all links work.

## Fixing existing entries

Missing paper or code links, wrong venues, typos: these are very welcome. Open a pull request, or an issue if you are unsure.

## New sections

If you think a new category is needed (e.g., a specific modality, or evaluation protocols for missingness), open an issue first so we can discuss it.

## License

By contributing, you agree that your contributions are released under the [CC0 1.0 Universal](LICENSE) license, like the rest of this list.
