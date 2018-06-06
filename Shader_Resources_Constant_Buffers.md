Shader Resources and Constant Buffers are managed by ShaderManager and ConstantBufferPool. 

Once shader/constant buffer are created, their life-time is the same as the EffectsManager. User should **never call dispose** on these resources manually in custom render cores, otherwise will break the resource sharing with other cores.