# CMMLU推理脚本
本项目在[CMMLU评测数据集](https://github.com/haonan-li/CMMLU)上测试了相关模型效果，其中测试集包含12.3K个选择题，涵盖52个学科。

接下来将介绍C-Eval数据集的预测方法
# 数据准备
从[CMMLU官方](https://github.com/haonan-li/CMMLU)指定路径下载评测数据集，并解压至data文件夹：

wget https://huggingface.co/datasets/haonan-li/cmmlu/resolve/main/cmmlu_v1_0_1.zip
unzip cmmlu_v1_0_1.zip -d data
将data文件夹放置于本项目的scripts/cmmlu目录下。
# 运行预测脚本
运行以下脚本：
`input=output`

model_path=path/to/chinese_llama2_or_alpaca2
output_path=path/to/your_output_dir

cd scripts/cmmlu
python eval.py \
    --model_path ${model_path} \
    --cot False \
    --few_shot False \
    --with_prompt True \
    --constrained_decoding True \
    --temperature 0.2 \
    --n_times 1 \
    --ntrain 5 \
    --do_save_csv False \
    --do_test False \
    --output_dir ${output_path} \
    --input_dir './data'
