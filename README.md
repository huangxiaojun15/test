https://hub.docker.com/r/lmsysorg/sglang-npu/tags)
https://github.com/Ascend/sglang/actions/runs/52889454157/job/163737789522?pr=1625
ascend-gy-4bm1ft.swr-pro.myhuaweicloud.com/base_image/ascend-ci/cann:9.3.0-a3-ubuntu22.04-py3.12-int-nightly
https://github.com/JavaPythonAIForBAT/sgl-kernel-npu/tree/feat/build-via-buildkitd
ttps://e-share.obs-website.cn-north-1.myhuaweicloud.com/?v2token=4q5yVpQXqg8Dg6Jpe43IUbOXKxV2NRCaA0v+4Qs76nAzE7A4JvATL6dRbWPc6kJ52oL+klug2GRPV1tLIGrTrmx2DoHIMSu4Ur4u7ndkQxh4M+x8PptAMNrJdJmSQACVXgk8q26l9FIhnm6nrerG+BwURLHX1jBGh9aZPeQ8P1krekdbE7qi11eWBjF+u5iub5XWWvUAjoT3iK62Z1+K/EeegqLOJhWuGFqZYYKVWtVLt5UKOIXZMBHgvUPa+CziRSbSjk6+QJ4t8be1/uJNBhxDX7SkESTHqZ2fF8IasOkPMTy3VqfOdryh11aTLaOjhFVwxdutgSgVK/A0fUALDh4V87ZF5t9Q+W9nrdB5VYXFGzIxDMkeqV8vkujkyiL/EmudgvE7MPVVlM9KkZvwgUMwiOBtWhQTvhzL6MUvRSl++4Lcm+paTz6A6rTq/00xDTVq9Qt/Bjf28wrUx45uRWe4ikORHLfVMuVsQ3cgFczpNzlsYamonzBvcQqSDTd/ZryOKhv39RTQnFuCV50Kssp5HHuQbRFUont/R+hYfuApuX5VrDpmU83XhbKkpnb9m4bxNL5VREi4Oluc/3FctgMN2Cz9PZYu705Y0/s4LBviE8NA+VBVu3sz38j4SM7K_CX0AZQGUT3zM6KkPAu0hoEZvfzve+B4Qnhq2L5HdCzE=_XcNvFnKHcbi9whmIAE5Myg
https://hub.docker.com/r/lmsysorg/sglang-npu-nightly/tags
https://sglang-npu.obs.cn-southwest-2.myhuaweicloud.com/memfabric/1.3.1/mooncake_transfer_engine_memfabric-0.3.14-cp312-cp312-manylinux_2_35_aarch64.whl

docker buildx build --provenance=false --platform linux/amd64 -t swr.cn-north-4.myhuaweicloud.com/xxx/xxx:latest --output=type=image,push=true,oci-mediatypes=false
# 安装并配置 obsutil 工具
              mkdir /usr/local/obsutil
              wget --no-verbose https://obs-community.obs.cn-north-1.myhuaweicloud.com/obsutil/current/obsutil_linux_arm64.tar.gz
              tar -zxvf obsutil_linux_arm64.tar.gz -C /usr/local/obsutil/
              ln -sf "$(ls -d /usr/local/obsutil/obsutil_linux_arm64_* | sort -V | tail -n1)/obsutil" /usr/local/bin/obsutil

              # 配置 OBS 凭据
              obsutil config -i=${AK_ASCEND} -k=${SK_ASCEND} -e=obs.cn-southwest-2.myhuaweicloud.com

https://github.com/vstone-w/sglang-cann93-p250-wheels/tree/1229-kernel-ci/wheels
runs-on: ${{ matrix.arch == 'x86_64' && 'linux-amd64-cpu-4' || 'linux-aarch64-cpu-4' }}
obs://ascend-artifcat-packages/pypi/packages/ascend/repos/pypi/nightly/sglang-npu
就是这个linthttps://github.com/sgl-project/sglang/blob/main/.github/workflows/lint.yml
https://github.com/vstone-w/sglang-cann93-p250-wheels/tree/1224/wheels
@黄孝君  依赖的wheel包，我都上传到私仓了，帮忙重出一个镜像，把这些打进去

source /usr/local/Ascend/ascend-toolkit/set_env.sh
python3 setup.py --arch-version 2201 --bin_deps all
git submodule update --init --recursive
自评绩效事实：1、作为CIE构建人员，参与H2多个需求版本的构建集成与发布工作，按计划完成代码编译、组件打包、产物校验及归档，及时响应临时构建和补丁版本需求，保障各版本稳定输出并按节奏转测交付。

2、持续参与CI构建流水线维护与优化，跟进编译环境、依赖配置和构建脚本问题，处理编译失败、依赖缺失、环境差异等构建异常多项，提升构建成功率与稳定性，保障版本构建和交付效率。

3、配合研发和测试定位构建失败及集成问题，梳理完善构建说明、操作流程和检查项，减少重复问题发生；同时做好构建记录与版本追溯，支撑版本质量控制和交付进度。

https://github.com/Ascend/cann-container-image

swr.cn-north-4.myhuaweicloud.com/sglang/cann:9.3.0_20261214181000-950-ubuntu22.04-py3.12
swr.cn-north-4.myhuaweicloud.com/sglang/cann:9.3.0_20261214181000-a3-ubuntu22.04-py3.12
这两镜像存在吗
quay.io/atlas_inference/cann:9.3.0_20261214181000-950-ubuntu22.04-py3.12  
quay.io/atlas_inference/cann:9.3.0_20261214181000-a3-ubuntu22.04-py3.12  
#!/usr/bin/env bash
set -euo pipefail

python3 -m pip install cann-shmem==1.7.0 \
  --index-url https://ascend.devcloud.huaweicloud.com/cann/pypi/simple/ \
  --trusted-host ascend.devcloud.huaweicloud.com
  
https://github.com/Ascend/cann-container-image/actions/runs/49732173685


这个就是你镜像中 media type 不是 docke ,而是 oci 的；
云侧给的方案： 使用docker buildx build命令并增加--provenance=false参数（仅适用于自构建的镜像，第三方镜像不支持该规避方案）
# 用法示例：
#   bash build_npu_whl.sh ./dist_npu
#   VERSION=0.5.14 bash build_npu_whl.sh ./dist_npu                    # 固定无 + 的版本（发公网 PyPI 必选）
#   PKG_NAME=sglang-npu VERSION=0.5.14 bash build_npu_whl.sh ./dist_npu # 发公网 PyPI 时改独立包名

REPO_ROOT="$(git rev-parse --show-toplevel 2>/dev/null || pwd)"
PYTHON_DIR="${REPO_ROOT}/python"
OUT_DIR="${1:-${REPO_ROOT}/dist_npu}"
PYTHON_BIN="${PYTHON_BIN:-python3}"
PKG_NAME="${PKG_NAME:-}"

export PYTHONDONTWRITEBYTECODE=1
export SGLANG_BUILD_RUST_EXTS=none

if [[ ! -f "${PYTHON_DIR}/pyproject_npu.toml" ]]; then
  echo "ERROR: 未找到 ${PYTHON_DIR}/pyproject_npu.toml，请在 sglang 仓库内运行。" >&2
  exit 1
fi

# 1. 检查 Python 版本与构建依赖
"${PYTHON_BIN}" - <<'PY'
import sys
if sys.version_info < (3, 11):
    raise SystemExit(f"ERROR: 需要 Python >= 3.11，当前为 {sys.version.split()[0]}")
PY

if ! "${PYTHON_BIN}" -c "import setuptools, setuptools_scm, wheel" >/dev/null 2>&1; then
  echo "ERROR: 缺少构建依赖，请先安装：" >&2
  echo "  ${PYTHON_BIN} -m pip install 'setuptools>=61.0' 'setuptools-scm>=8.0' wheel build" >&2
  exit 1
fi

# 2. 备份原始文件，退出时无条件还原
BACKUP_PYPROJECT="$(mktemp)"
cp "${PYTHON_DIR}/pyproject.toml" "${BACKUP_PYPROJECT}"
HAD_README=0; [[ -e "${PYTHON_DIR}/README.md" ]] && HAD_README=1
HAD_LICENSE=0; [[ -e "${PYTHON_DIR}/LICENSE" ]] && HAD_LICENSE=1

cleanup() {
  cp "${BACKUP_PYPROJECT}" "${PYTHON_DIR}/pyproject.toml"
  rm -f "${BACKUP_PYPROJECT}"
  [[ "${HAD_README}" -eq 0 ]] && rm -f "${PYTHON_DIR}/README.md"
  [[ "${HAD_LICENSE}" -eq 0 ]] && rm -f "${PYTHON_DIR}/LICENSE"
  rm -rf "${PYTHON_DIR}/build" "${PYTHON_DIR}"/*.egg-info
}
trap cleanup EXIT

# 3. 清理旧构建产物与源码 __pycache__，避免把 .pyc 缓存打进 wheel
mkdir -p "${OUT_DIR}"
rm -rf "${PYTHON_DIR}/build" "${PYTHON_DIR}"/*.egg-info
find "${PYTHON_DIR}/sglang" -type d -name "__pycache__" -prune -exec rm -rf {} +
find "${PYTHON_DIR}/sglang" -type f \( -name "*.pyc" -o -name "*.pyo" \) -delete

cp "${REPO_ROOT}/README.md" "${PYTHON_DIR}/README.md"
cp "${REPO_ROOT}/LICENSE" "${PYTHON_DIR}/LICENSE"

https://github.com/baimangmang3/DeepGEMM-Ascend-public/tree/develop/main

src = Path(sys.argv[1]).read_text(encoding="utf-8")
dst = Path(sys.argv[2])
pkg_name = sys.argv[3].strip()

# 排除 kernels/aot、__pycache__、*.pyc、*.pyo、*.so
extra_excludes = '''[tool.setuptools.exclude-package-data]
"*" = [
  "__pycache__/*",
  "**/__pycache__/*",
  "*.pyc",
  "**/*.pyc",
  "*.pyo",
  "**/*.pyo",
  "*.so",
  "**/*.so",
  "*.a",
  "**/*.a",
]
"sglang" = [
  "kernels/aot/*",
  "kernels/aot/**/*",
]
'''
if "[tool.setuptools.exclude-package-data]" in src:
    src = src.replace("[tool.setuptools.exclude-package-data]\n", extra_excludes, 1)
else:
    src += "\n" + extra_excludes

if "sglang.kernels.aot*" not in src:
    src = re.sub(
        r'(\[tool\.setuptools\.packages\.find\]\s*exclude\s*=\s*\[)',
        r'\1\n  "sglang.kernels.aot*",',
        src,
        count=1,
    )

if "sglang/kernels/aot*" not in src:
    src = re.sub(
        r'(\[tool\.wheel\]\s*exclude\s*=\s*\[)',
        r'\1\n  "sglang/kernels/aot*",',
        src,
        count=1,
    )

# 可选替换包名（含 optional-dependencies 自引用）
if pkg_name and pkg_name != "sglang":
    src = re.sub(r'^name\s*=\s*"sglang"', f'name = "{pkg_name}"', src, count=1, flags=re.MULTILINE)
    src = src.replace('"sglang[', f'"{pkg_name}[')

# 校验生成的 TOML 语法合法
tomllib.loads(src)
dst.write_text(src, encoding="utf-8")
PY

# 5. 可选固定版本号
if [[ -n "${VERSION:-}" ]]; then
  export SETUPTOOLS_SCM_PRETEND_VERSION="${VERSION#v}"
  echo ">>> 使用指定版本: ${SETUPTOOLS_SCM_PRETEND_VERSION}"
fi

# 6. 构建 wheel
echo ">>> 开始构建精简 NPU wheel ..."
(
  cd "${PYTHON_DIR}"
  if "${PYTHON_BIN}" -c "import build" >/dev/null 2>&1; then
    "${PYTHON_BIN}" -m build --wheel --no-isolation --outdir "${OUT_DIR}"
  else
    "${PYTHON_BIN}" -m pip wheel . --no-build-isolation --no-deps -w "${OUT_DIR}"
  fi
)

# 7. 严格校验产物内容
WHEEL_PATH="$(ls -t "${OUT_DIR}"/*.whl | head -n 1)"
"${PYTHON_BIN}" - "${WHEEL_PATH}" "${VERSION:-}" <<'PY'
import sys
import zipfile
from email.parser import BytesParser

whl, pinned_ver = sys.argv[1], sys.argv[2]
with zipfile.ZipFile(whl) as zf:
    infos = zf.infolist()
    names = [i.filename for i in infos]
    meta_file = [n for n in names if n.endswith(".dist-info/METADATA")][0]
    meta = BytesParser().parsebytes(zf.read(meta_file))

    pyc = [n for n in names if "__pycache__" in n or n.endswith((".pyc", ".pyo"))]
    aot = [n for n in names if n.startswith("sglang/kernels/aot/")]
    bins = [n for n in names if n.endswith((".so", ".a", ".dylib", ".dll"))]
    deps = meta.get_all("Requires-Dist") or []
    cuda_kw = ("cuda", "flashinfer", "sglang-kernel", "nvshmem", "cutlass", "nvidia", "sgl-fa3", "sgl-deep-ep", "sgl-deep-gemm", "sgl-flash-mla")
    cuda_deps = [d for d in deps if any(k in d.lower() for k in cuda_kw)]

    assert not pyc, f"仍包含 .pyc/__pycache__: {pyc[:5]}"
    assert not aot, f"仍包含 kernels/aot: {aot[:5]}"
    assert not bins, f"包含二进制库: {bins[:5]}"
    assert not cuda_deps, f"误包含 CUDA 依赖: {cuda_deps}"
    assert "sglang/_version.py" in names, "缺少 sglang/_version.py"
    assert any(n.startswith("sglang/srt/hardware_backend/npu/") for n in names), "缺少 NPU 后端"
    if pinned_ver:
        assert "+" not in meta["Version"], f"版本号仍包含 '+': {meta['Version']}"

    comp_mb = sum(i.compress_size for i in infos) / 1024 / 1024
    raw_mb = sum(i.file_size for i in infos) / 1024 / 1024
    print(f">>> 校验通过: {meta['Name']}=={meta['Version']}")
    print(f"    文件数: {len(names)} | 压缩: {comp_mb:.2f} MB | 解压: {raw_mb:.2f} MB")
PY

ls -lh "${WHEEL_PATH}"
