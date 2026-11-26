# SR_PySINDy

Os testes retirados do dataset COMFAULDA para rodar via scripts do Colab.

Foram retirados do dataset os seguintes dados:

- Operação normal (dados arredondados):
    - Rotação do motor em torno de 13Hz;
    - Rotação do motor em torno de 14Hz.

- Falhas únicas:
    - Horizontal_misalignment_0_5mm;
    - Unbalance_6_g;
    - Unbalance_30_g;
    - Vertical_Misalignment_0.51_mm;
    - Vertical_Misalignment_1.91_mm.

- Falhas combinadas: 
    - Unbalance+Horizontal_misalignment, para 6g e 30g com misalignment de 0.5 em ambos;
    - Unbalance+Vertical_Misalignment, para 6g e 30g com misalignment de 0.51 em ambos;
    - Vertical_misalignment+Horizontal_misalignment, para Ver. misalignment de 0.51 e 1.91 com Hor. misalignment de 0.5 em ambos.
 
> Todos os casos de falhas únicas e falhas combinadas consideram apenas as duas rotações de motor retiradas para a operação normal (12.82Hz e 13.77Hz).

