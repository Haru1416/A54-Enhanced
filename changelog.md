# A54 Enhanced — v2.38

Resumo de tudo que mudou depois da v2.31 (a última versão com o driver GPU Mali r54p1 incluído).

## Novidades
- **v2.38 — Action**: nova opção "Reiniciar serviços da câmera" (os dois `pkill`) na aba de ação.
- **v2.38 — Boot**: com uma lib de câmera no módulo, os serviços da câmera são reiniciados em todo boot (cobre desativar → ativar → reiniciar o módulo).
- **v2.38 — Vulkan**: ao ligar, `vendor.debug.c2.sbwc.enable=false`; ao desligar, `=true`.
- **v2.38**: `dalvik.vm.dex2oat64.enabled=true` no `system.prop`.
- **v2.38 — UN1CA "Disable app compaction"**: `use_compaction=false` aplicado a cada boot (equivalente ao patch do services.jar).
- **Reinício da câmera no boot**: ao trocar a lib de câmera, os serviços (`camera.provider`/`cameraserver`) são reiniciados sozinhos no próximo boot, sem precisar de `pkill` manual (o `pkill` ainda é tentado na hora e há fallback via `kill`).
- **Atualização pelo KernelSU**: o módulo agora tem `updateJson`; o gerenciador avisa e baixa novas versões deste repositório.
- **Zoom digital da câmera** (até 25x): opção no setup e na aba Action (Original / 15x / 20x / 25x). Corrige a tabela do app Samsung Camera e o limite máximo do HAL (`zoomRatioRange` / `availableMaxDigitalZoom`).
- **Câmera Camera-Patcher**: base com RAW + hardware level FULL + YUV reprocessing, selecionável no setup/Action.
- **Opção RAW**: liga/desliga `CAMERA_SUPPORT_PICTURE_FORMAT` (camera-feature.xml) no setup e no Action.
- **Reinício dos serviços da câmera** automático após trocar a lib (`camera.provider` e `cameraserver`), sem reboot.
- **Vulkan opcional**: pergunta no setup e no Action; se "não", remove `debug.hwui.renderer=skiavk`.
- **Live Blur**: pergunta no setup e alternável no Action sem reinstalar.
- Setup com seleção de grupos de ajustes.

## Mudanças
- **Driver GPU removido** (causava instabilidade).
- Debloat, receptores desativados e lista de componentes removidos; `service.sh` desfaz o que versões antigas desativaram.
- Verificação de firmware menos rígida (aceita mesmo tamanho + tabela de zoom) e mostra o motivo quando recusa.
- `module.prop`: nome "A54 Enhanced", descrição atualizada.
