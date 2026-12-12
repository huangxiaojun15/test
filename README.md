set -ex
echo 'begin'
# 下载obs
mkdir /usr/local/obsutil
wget --no-verbose https://obs-community.obs.cn-north-1.myhuaweicloud.com/obsutil/current/obsutil_linux_arm64.tar.gz
tar -zxvf obsutil_linux_arm64.tar.gz -C /usr/local/obsutil/
ln -sf "$(ls -d /usr/local/obsutil/obsutil_linux_arm64_* | sort -V | tail -n1)/obsutil" /usr/local/bin/obsutil
export PYTHON_HOME=/opt/python/${py_version}
export PATH=/opt/python/${py_version}/bin:/usr/bin:$PATH
pip3 install twine

obsutil config -i=${AK} -k=${SK} -e=obs.cn-north-4.myhuaweicloud.com
cd ${WORKSPACE}
mkdir mf_release
obsutil cp -r -f obs://obs-memfabric-hybrid/mf/${service_branch}/${release_number} mf_release -flat
python3 -m twine upload --verbose -u __token__ -p ${pypi_token} mf_release/memfabric_hybrid-*_aarch64.whl

https://eulermaker.openeuler.openatom.cn/package/build-record?osProject=BeiMing_openEuler2403_SP5&packageName=ubs-engine&jobId=cbs.A41212171600695NN4RZHG83
