# infra

Training infrastructure, copied unmodified into each project's `utils/`.

| File | Holds |
| --- | --- |
| `trainer.py` | `Trainer`: builds models, trains, evaluates, saves, resumes |
| `base_model.py` | `BaseModel`: base class of every model, records its constructor arguments |
| `loss.py` | `Metric`: interface of a metric (`reset`, `update(**step_output)`, `compute`) |
| `load_args.py` | `load_args`: reads a run file into a namespace |

## Usage

Everything is a dict keyed by name, also with a single model.

```python
trainer = Trainer(
    model_class={"encoder": Encoder, "decoder": Decoder},
    config_path="modeling/run.json",   # {"encoder": {...kwargs}, "decoder": {...kwargs}}
    save_dir="ckpts/run",
    optimizer=lambda models: {"ae": Adam([*models["encoder"].parameters(), *models["decoder"].parameters()])},
    scheduler=lambda optimizers: {"ae": CosineAnnealingLR(optimizers["ae"], T_max=max_steps)},
    grad_clip_norm={"ae": 1.0},        # per optimizer
    ema_decay={"decoder": 0.999},      # per model
)
trainer.train(max_steps=max_steps, train_step=train_step, train_loader=train_loader,
              eval_step={"val": eval_step}, eval_loaders={"val": val_loader}, eval_metrics={"val": {"mse": MSE()}})
```

```python
def train_step(models, batch, update):       # one batch
    pred = models["decoder"](models["encoder"](batch["x"]))
    update(mse(pred, batch["x"]))            # backward, clip, step, schedule, zero the gradients
    return {"pred": pred.detach(), "x": batch["x"]}   # keyword arguments of every train metric

def eval_step(models, batch):
    return {"pred": models["decoder"](models["encoder"](batch["x"])), "x": batch["x"]}
```

## Rules

- `update(loss)` steps every optimizer. `update(loss, ["d"])` steps only the named ones, with
  gradients reaching only their parameters. A call of `train_step` may call it any number of times.
- `update(loss, accumulate=4)` accumulates: each call adds the gradient of `loss / 4` and the
  fourth applies them. Calls of `train_step` that leave gradients waiting form one step with the
  call that applies them, so `max_steps`, the intervals, and `step_N.pth` count updates, while
  `train_step` and the train metrics still run once per batch.
- Each `update` takes a loss from its own forward pass.
- `train_loader` is iterated again when exhausted, so it is never a one-shot iterator.
- With several processes, an `eval_step` over a `DataLoader` returns only tensors whose first
  dimension is the batch.
- A scheduler has the name of the optimizer it follows and steps once per update of it.
- A parameter in no optimizer takes no gradient. A model with no parameter in any optimizer is
  frozen and stays in evaluation mode.
- An average of a model moves once per step that updates the model. Evaluation uses the
  average of every model that has one.
- `config_path` ending in `.pth` resumes the whole run. With no `optimizer` it only evaluates,
  on the averages the checkpoint stores.
- In the model file, `"teacher": "ckpts/run/step_1000.pth:decoder"` takes that model, architecture
  and weights, from another checkpoint.

## Conventions

- A network whose parts are updated separately is split into one model per part and composed in
  `step.py`. Multi-GPU training requires this.
- Calls that carry gradients go through `model(x)`, never through another method of the model.
