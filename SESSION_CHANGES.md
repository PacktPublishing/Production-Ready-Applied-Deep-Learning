# Session record: update example code to current library releases

Written for a second agent to re-check the work. Treat every claim here as something to verify.
This file is a review aid; it is not meant to be committed.

## The task

The repo holds example code for the book *Production-Ready Applied Deep Learning*. It was written for old
PyTorch, TensorFlow and AWS releases. A reader reported that `Chapter_3/PyTorch.ipynb` fails on
`pytorch_lightning.core.lightning`.

The author asked for:
- examples that work with the latest library versions;
- code blocks kept as incomplete fragments, as in the book;
- minimal changes, with no added or rewritten process description unless needed;
- a note at the top of the README pointing to the book-version code.

Decisions the author made during planning:
- scope is everything, not only PyTorch and AWS;
- SageMaker is ported to SDK v3;
- retired tools get the closest replacement;
- the README links to a branch named `book-edition`.

## Repository state

- Base: `main` at `4f9c198`. Work is on local branch `update-latest-libs`.
- **Nothing is committed or pushed.** 27 tracked files are modified (`git diff`).
- `book-edition` **does not exist yet**. The author creates it from `4f9c198` before merging.
- In notebooks, only cell sources changed. Saved outputs are old. Two notebooks also lost cells (Ch7: one, Ch8: two).

## Versions tested

Python 3.13, linux/amd64 (Docker): torch 2.15.0 (CPU), pytorch-lightning 2.6.6, torchmetrics 1.9.0,
TensorFlow 2.22.0, Keras 3.16.0, tf-keras 2.22.0, sagemaker 3.32.0, scikit-learn 1.10.0, pandas 3.1.2,
numpy 2.5.x, shap 0.54.1, mlflow 3.18.1, wandb 0.31.3, onnx2tf 2.6.9, onnx2pytorch 0.6.0, pyspark 4.3.0.

## Changes

Cell numbers are 0-based indices into `cells` in the **current** files.

| File | Cells | Change |
|---|---|---|
| `README.md` | top | Note linking to `book-edition` |
| `Chapter_2/README.md`, `anaconda/setup_virtual_env.md` | | Python 3.8 → 3.13 |
| `Chapter_2/anaconda/requirements.txt` | | Removed elephas, analytics-zoo, BigDL; `matplotlib-base` → `matplotlib`; `pytables` → `tables` |
| `data_preproessing/bag_of_words_tf_idf.py` | | nltk `punkt` → `punkt_tab` |
| `data_preproessing/pca.py` | | `plt.xlim(0, 8, 1)` → `plt.xlim(0, 8)` |
| `google_scholar/fill_missing.py` | | `fillna(inplace=True)` → assignment (pandas 3) |
| `dockerfile-cpu/Dockerfile` | | `quay.io` base pinned to `python-3.13`; torch and Lightning via pip; Spark 4.3.0, Java 17; removed elephas, facets, analytics-zoo, BigDL |
| `dockerfile-cpu-ami`, `dockerfile-gpu-ami` | | Base → TF 2.21 `amzn2023-sagemaker` images; `apt-get` → `dnf`; Spark 4.3.0, Java 21; removed smdebug, eli5, and (CPU) Horovod, OpenMPI, OpenSSH; `tensorflow-gpu` → `tensorflow`; `pandas-profiling` → `ydata-profiling`; added `tf-keras` |
| `Chapter_3/PyTorch.ipynb` | 9 | Lightning import; `accuracy(..., task="binary")` |
| `Chapter_3/TensorFlow.ipynb` | 51, 54, 59, 65, 66, 90 | Tuple input shapes; separate Adam per model; `reset_state()` |
| `Chapter_4/W&B.ipynb` | 14, 22, 28 | `WandbMetricsLogger`; added missing `super().__init__()` |
| `Chapter_4/mlflow.ipynb` | 26 | `mlflow.tensorflow.log_model(model, name="models")`; tuple input shape |
| `Chapter_5/sagemaker/cifar10-tensorflow.ipynb` | 1, 2, 5-9 | See SageMaker below |
| `Chapter_5/spark/spark.ipynb` | 4, 6, 14, 20 | Spark 4.3.0 and Java 17; `from __future__` moved to cell top; `%%time` moved to first line |
| `Chapter_6/TensorFlow.ipynb` | 18, 21, 22, 31, 32, 36, 37 | Tuple input shape; optimizer and `compile` inside `strategy.scope()` |
| `Chapter_7/Secret_of_DL_models.ipynb` | 0, 1, 3, 6-8, 14, 15 | eli5 → sklearn `permutation_importance`; new `score` function; SHAP indexing |
| `Chapter_8/onnx.ipynb` | 3, 7, 18, 26, 27, 30, 31 | `model.export`; output name read from the session; onnx-tf and onnx2keras → onnx2tf; fixed a curly quote and an unclosed parenthesis in a markdown snippet |
| `Chapter_10/*_tf.ipynb` (three) | first TF import | `TF_USE_LEGACY_KERAS=1`; in quantization, also a fresh optimizer (cell 30) |
| `Chapter_9/sagemaker/*.ipynb` (four), `README.md` | | See SageMaker below; README link label for the EI notebook |

### SageMaker (v2 → v3)

- Estimators → `ModelTrainer` + `image_uris.retrieve`; `.fit` → `.train`.
- `.deploy` → `ModelBuilder(...).build()` then `.deploy()`; `predict` → `invoke`; `delete_endpoint` → `delete`.
- Images: TF 2.21 training, TF 2.20 inference, PyTorch 2.10 training, PyTorch 2.6 inference.
- Training scripts must now sit in a `code/` folder (stated in cell comments).
- Readers are told to change `mnist_classifier.save(` to `.export(` in the downloaded `mnist-2.py`.
- PyTorch job sets `MASTER_ADDR=algo-1`, `MASTER_PORT=7777`.
- `parameter_server` distribution removed; `instance_count` is still 2.
- Elastic Inference notebook now deploys to an ordinary CPU endpoint, with TF 1.x / Python 2 training updated.
- `smexperiments` → boto3 `create_experiment`, `create_trial`, `associate_trial_component`.
- CIFAR training cell: private `s3://` paths → `SM_CHANNEL_*` / `SM_MODEL_DIR` with local fallbacks; `lr`/`decay` → `InverseTimeDecay`; `tf.io.decode_raw`; `model.export`.
- The dead `generate_cifar10_tfrecords.py` link now points to a fixed commit.

## What was verified, and how

**Ran without errors, locally**
- Ch3 (both), Ch4 mlflow, Ch6 (both), Ch7, Ch8, Ch10 (all six). Ch3 PyTorch with only the import fixed was also run and failed with `accuracy() missing ... 'task'`.
- W&B in offline mode.
- Chapter 2 scripts, except `google_scholar.py` and `get_image_data.py`.
- Jupyter Dockerfile: built in its final form; TF 2.21.0 (not 2.22), torch, Lightning and pyspark import; a local Spark session counts rows.

**Run conditions that limit those results**
- Ch6 PyTorch: 1 epoch instead of 10; cells 12-15, 18, 19 (GPU) skipped.
- Ch6 TensorFlow: cells 6 and 29-33 skipped. **The edits to cells 31 and 32 were never executed.**
- Ch8: the cells that run `ls` and show an image were skipped. The markdown snippets in cells 30 and 31 were checked separately in equivalent form, not copied verbatim.
- W&B: 2 epochs; the artifact download cell and the `pip install` cell skipped.
- Spark notebook: cells 3-7 and 10 (Colab setup, Drive mount) skipped and data paths rewritten to local files. **The edits to cells 4 and 6 were never executed.** `us-counties.csv` was a two-row stand-in.
- CIFAR training cell: run as a shortened script on random data; only the SGD branch.

**Run against a stubbed AWS client only** (request parameters validated against the botocore models; replies faked)
- All Ch9 notebooks, the CIFAR notebook's job cells, and the CloudWatch notebook. No real job, image pull, or endpoint.

**Partly or not verified**
- CPU AMI image: built through step 27 of 28 (public ECR mirror of the base), then disk filled during `pip install pyspark`. The eli5 removal came after that build. The container was never started.
- GPU AMI image, `dvc_mlflow.ipynb`, Glue script, live AWS, Colab, GPU cells: not run.
- Requirements files: dependency resolution dry run only.

## Where to look hardest

1. **Endpoint cleanup changed behaviour.** v2 `delete_endpoint()` also removed the endpoint configuration by default. v3 `Endpoint.delete()` likely leaves the configuration and model behind. Check, and add deletes if so.
2. **`Chapter_7` `score` function.** It used to return one value per sample and now returns a scalar. It returns RMSE, where lower is better, while `permutation_importance` assumes higher is better, so importance signs may be inverted. The eli5 version appears to have had the same convention.
3. **`Chapter_7` `force_plot`.** It still passes the raw DataFrame `data` as features, whose columns do not correspond to the 10 model inputs. It runs, but the labels may be meaningless.
4. **Version gaps in SageMaker.** A TF 2.21 SavedModel served on 2.20, and a PyTorch 2.10 checkpoint loaded on 2.6, are untested.
5. **Request payloads in the TF notebooks.** They send input shaped `(1, 1, 3, 3)` to a model trained on 28x28 images. This predates the session and would likely fail on a real endpoint. `tf-inference` never invokes its endpoint.
6. **AMI Dockerfiles.** The base images are now SageMaker variants. Whether their entrypoint allows the README's `docker run -p 8888:8888` to start Jupyter is unchecked.
7. **Missing dependencies for readers.** The test environment needed packages installed by hand, including `importlib_resources` (for `tensorflow_datasets` in Ch3), `pyspark`, `tf-keras`, `tensorflow-model-optimization`, `onnx2tf`, `onnxscript`, Java and Chromium. Check what each Dockerfile and requirements file actually provides.
8. **Scope of replacements.** eli5 was not on the list of retired tools the author approved; it was replaced because eli5 0.16 fails to import with scikit-learn 1.10.

## Known issues left unchanged

- Last cell of the Spark notebook is a list of URLs and raises `SyntaxError`.
- `get_image_data.py` writes bytes to a text-mode file.
- `Chapter_2/README.md` says `pip install -r requirements` (no `.txt`).
- CIFAR `metric_definitions` matches `val_acc:`, but Keras logs `val_accuracy:`.
- `torch.ao.quantization` in Ch10 is deprecated but still works.
- EKS and EC2 READMEs still describe older tooling.

## Open question for the author

SageMaker v3 offers no TensorFlow parameter-server option. The sample `mnist-2.py` uses no distribution
strategy, so two instances train separate copies and only the first saves. Should `instance_count` become 1
in `tf-inference.ipynb` and `ei-inference.ipynb`?

## Side effects on the author's machine

Docker builds filled the disk to about 1 GB free and crashed Docker Desktop. It was restarted, which also
restarted the `mira_postgres` container. Only the test container, images and build cache created in this
session were removed. Test scripts are in the session scratchpad, which may be cleared:
`/Users/jaejunlee/claude_tmp/claude-501/s/330001728460/scratchpad/scripts/`
(`run.py` runs notebook cells, `fakeaws.py` is the AWS stub).
