`default_nettype none

module linupro64_top #(
    parameter int HARTS = 16,
    parameter logic [63:0] RESET_PC =
        64'h0000_0000_8000_0000
) (
    input logic clk,
    input logic reset_n,
    input logic [HARTS-1:0] hart_release,

    output logic [HARTS-1:0][63:0] imem_addr,
    output logic [HARTS-1:0] imem_req,
    input logic [HARTS-1:0][31:0] imem_rdata,
    input logic [HARTS-1:0] imem_ready,

    output logic [HARTS-1:0][63:0] dmem_addr,
    output logic [HARTS-1:0][63:0] dmem_wdata,
    output logic [HARTS-1:0][7:0] dmem_wstrb,
    output logic [HARTS-1:0] dmem_req,
    input logic [HARTS-1:0][63:0] dmem_rdata,
    input logic [HARTS-1:0] dmem_ready,

    output logic [HARTS-1:0][63:0] debug_pc,
    output logic [HARTS-1:0] retired
);

    genvar h;

    generate
        for (h = 0; h < HARTS; h++) begin : g_harts

            linupro64_hart #(
                .RESET_PC(RESET_PC)
            ) u_hart (
                .clk(clk),
                .reset_n(reset_n),
                .run_enable(hart_release[h]),
                .hart_id(64'(h)),

                .imem_addr(imem_addr[h]),
                .imem_req(imem_req[h]),
                .imem_rdata(imem_rdata[h]),
                .imem_ready(imem_ready[h]),

                .dmem_addr(dmem_addr[h]),
                .dmem_wdata(dmem_wdata[h]),
                .dmem_wstrb(dmem_wstrb[h]),
                .dmem_req(dmem_req[h]),
                .dmem_rdata(dmem_rdata[h]),
                .dmem_ready(dmem_ready[h]),

                .debug_pc(debug_pc[h]),
                .retired(retired[h])
            );

        end
    endgenerate

endmodule

`default_nettype wire
